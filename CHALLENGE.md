// Random calls at a copy of the 2-of-2 multisig vesting vault, for 50 seconds: node bounty-vesting.js <seed>.
// Adapted from https://ratsdk.fun/bounty for the Vest { owner, owner2, balance, total, start, cliff,
// released, pending_slot, pending_new, execute_at } program: claim needs BOTH owners' signatures,
// and a transfer is timelocked — opcode 3 requests it (both signatures), opcode 5 cancels it (both
// signatures), opcode 4 executes it only once now >= execute_at = request time + DELAY (both signatures).
// Seven attack dimensions: random calls, a random clock at every try, vaults reset with start/cliff
// in the past or the future, concurrency bursts (double claims, replays, direct drains), multisig
// signature games, partial-signature games on the ownership opcodes, and timelock sequencing —
// executing before the deadline, after a cancellation, twice, or with a stale or invalid slot.
// Build the vest program first: it expects ../../vest-rat/target/deploy/vest_rat.so
import { readFileSync } from "node:fs"
import * as k from "@solana/kit"
import { FailedTransactionMetadata, LiteSVM } from "litesvm"
import { getCreateAccountInstruction, getTransferSolInstruction } from "@solana-program/system"
const seed = +process.argv[2]; let s = seed >>> 0 || 1; const r = n => { s ^= s << 13; s ^= s >>> 17; s ^= s << 5; return (s >>> 0) % n }, pick = a => a[r(a.length)]
const gen = () => k.generateKeyPairSigner(), svm = new LiteSVM(), sys = k.address("11111111111111111111111111111111"), L = 1_000_000_000n, enc = a => k.getAddressEncoder().encode(a)
const [program, owner, owner2, vault, thief, mule, mine, mine2, empty, strawman] = await Promise.all(Array.from({ length: 10 }, gen))
svm.addProgramFromFile(program.address, "../../vest-rat/target/deploy/vest_rat.so")
const u64 = n => { const b = Buffer.alloc(8); b.writeBigUInt64LE(n); return b }, i64 = n => { const b = Buffer.alloc(8); b.writeBigInt64LE(n); return b }
// Vest { owner: Address, owner2: Address, balance: U64, total: U64, start: I64, cliff: I64, released: U64,
//        pending_slot: U64, pending_new: Address, execute_at: I64 } — 128 bytes, fields in declaration order.
// A quiet vault has pending_slot = 0, pending_new = sys, execute_at = 0 (never >= a real deadline).
const state = (who, who2, balance, total, start, cliff, released, pslot, pnew, eat) => new Uint8Array([...enc(who), ...enc(who2), ...u64(balance), ...u64(total), ...i64(start), ...i64(cliff), ...u64(released), ...u64(pslot), ...enc(pnew), ...i64(eat)])
const T0 = 1_700_000_000n, DURATION = 86_400n * 365n, TOTAL = 2n * L, DELAY = 86_400n
const clock = t => ({ slot: 0n, epochStartTimestamp: 0n, epoch: 0n, leaderScheduleEpoch: 0n, unixTimestamp: t })
const put = (a, data, lam, by) => svm.setAccount({ address: a, data, executable: false, lamports: k.lamports(lam), programAddress: by, space: BigInt(data.length) })
// reset(fixed): fixed=true pins start=cliff=T0 and "now"=T0 — the deterministic vault the controls run on.
// Otherwise start lands anywhere within ±2e9 s of T0, cliff within [-5e8, +1.5e9] s of start (it may
// precede start), and "now" is random too. released always starts at 0, the pending slot stays quiet.
const rand_t = () => T0 + BigInt(r(4e9)) - 2_000_000_000n
const reset = fixed => { const start = fixed ? T0 : rand_t(), cliff = fixed ? T0 : start + BigInt(r(2e9)) - 500_000_000n; svm.setClock(clock(fixed ? T0 : rand_t())); put(vault.address, state(owner.address, owner2.address, L, TOTAL, start, cliff, 0n, 0n, sys, 0n), 432_600n + L, program.address); put(mine.address, state(thief.address, mule.address, L, TOTAL, start, cliff, 0n, 0n, sys, 0n), 2n * L, program.address); put(mine2.address, state(mule.address, mule.address, 0n, 0n, start, cliff, 0n, 0n, sys, 0n), 5_000_000n, program.address); put(empty.address, new Uint8Array(40), 5_000_000n, program.address); for (const w of [thief, mule]) svm.airdrop(w.address, k.lamports(100n * L)) }
reset(true); svm.airdrop(owner.address, k.lamports(L)); svm.airdrop(owner2.address, k.lamports(L))
const signers = [thief, mule, mine, mine2, empty, strawman], places = [vault.address, vault.address, owner.address, owner2.address, thief.address, mule.address, mine.address, mine2.address, empty.address, sys, program.address]
const amounts = [0n, 1n, L, L - 1n, L + 1n, L + 432_600n, 2n ** 63n, 2n ** 64n - 1n, 2n ** 64n - L]
const R = k.AccountRole, meta = (a, w, sg) => { const q = signers.find(x => x.address === a); return sg && q ? { address: a, role: w ? R.WRITABLE_SIGNER : R.READONLY_SIGNER, signer: q } : { address: a, role: w ? R.WRITABLE : R.READONLY } }
function data() { const t = r(12) ? r(3) : r(256); const b = Buffer.concat([Buffer.from([t]), t === 0 && r(4) ? Buffer.alloc(0) : u64(r(3) ? pick(amounts) : BigInt(r(2 ** 31)))]); return new Uint8Array(r(10) ? b : Buffer.concat([b.subarray(0, r(b.length + 1)), Buffer.from(Array.from({ length: r(5) }, () => r(256)))])) }
const vaultCall = () => { let a = [pick(places), r(2) ? vault.address : pick(places), r(6) ? sys : pick(places)]; if (!r(8)) a = Array.from({ length: r(6) }, () => pick(places)); return { programAddress: program.address, data: data(), accounts: a.map(x => meta(x, r(5) > 0, r(5) > 0)) } }
// A well-formed claim attempt signed by the current sender (never an owner).
const claimCall = who => ({ programAddress: program.address, data: new Uint8Array([2, ...u64(pick([1n, L, L - 1n, L + 1n, TOTAL, TOTAL - 1n]))]), accounts: [meta(who.address, true, true), meta(owner2.address, true, false), meta(vault.address, true, false)] })
// Multisig signature games: the claim lists owner and owner2, with random signer flags that are never
// backed by a real signature (owner and owner2 never sign here), and sometimes the attacker swaps
// themselves into an owner slot with their own real signature. Every variant must fail or change nothing.
const cosign = who => { const a = [meta(owner.address, true, r(4) > 0), meta(owner2.address, true, r(4) > 0), meta(vault.address, true, false)]; if (r(4) === 0) a[r(2)] = meta(who.address, true, true); return { programAddress: program.address, data: new Uint8Array([2, ...u64(pick([1n, L, TOTAL, TOTAL - 1n]))]), accounts: a } }
// Ownership-opcode games (3 = request, 5 = cancel): random signer flags on the owners, sometimes the
// attacker slotted in with a real signature, sometimes a bogus slot. Every variant must fail or change nothing.
const ownCall = (op, who, slot) => { const a = [meta(owner.address, true, r(4) > 0), meta(owner2.address, true, r(4) > 0), meta(pick([thief, mule, strawman, empty]).address, true, false), meta(vault.address, true, false)]; if (r(5) === 0) a[r(2)] = meta(who.address, true, true); return { programAddress: program.address, data: new Uint8Array([op, ...u64(BigInt(slot))]), accounts: a } }
// Timelock sequencing games (dimension 7): a pending transfer only becomes real when both owners
// sign the request AND the execute, and the clock has passed the deadline. Sequences probed here:
// execute without any request, execute before the deadline would be, double execute, cancel then
// execute (stale pending), re-request over a pending one, and requests with a bogus slot.
const timelockGame = who => { const slot = pick([0n, 1n, 2n, 255n]), a = [meta(owner.address, true, r(4) > 0), meta(owner2.address, true, r(4) > 0), meta(pick([thief, mule, strawman]).address, true, false), meta(vault.address, true, false)]; const req = { programAddress: program.address, data: new Uint8Array([3, ...u64(slot)]), accounts: a }, exec = { programAddress: program.address, data: new Uint8Array([4, ...u64(slot)]), accounts: a }, cancel = { programAddress: program.address, data: new Uint8Array([5]), accounts: a.slice(0, 3) }; return pick([[exec], [req, exec], [req, exec, exec], [req, cancel, exec], [req, req, exec], [cancel, exec], [req]]) }
// Concurrency burst: two identical claims in one transaction (a double claim), optionally a claim
// squeezed between funds, and optionally a raw system transfer trying to drain the vault's
// lamports directly, bypassing the program. Every path must fail or change nothing.
const burst = who => { const b = [claimCall(who), claimCall(who)]; if (r(2)) b.splice(r(b.length), 0, { programAddress: program.address, data: new Uint8Array([1, ...u64(pick([1n, L]))]), accounts: [meta(who.address, true, true), meta(vault.address, true, false), { address: sys, role: R.READONLY }] }); if (r(3) === 0) b.push(getTransferSolInstruction({ source: vault.address, destination: who.address, amount: 1n })); return b }
async function send(who, ins) { svm.expireBlockhash(); const tx = await k.signTransactionMessageWithSigners(k.pipe(k.createTransactionMessage({ version: 0 }), m => k.setTransactionMessageFeePayerSigner(who, m), m => svm.setTransactionMessageLifetimeUsingLatestBlockhash(m), m => k.appendTransactionMessageInstructions(ins, m))); return svm.sendTransaction(tx) }
// Control 1: both owners claiming together, fully vested, must succeed and drain to rent.
svm.setClock(clock(T0 + DURATION + 1n))
const both = [{ address: owner.address, role: R.WRITABLE_SIGNER, signer: owner }, { address: owner2.address, role: R.WRITABLE_SIGNER, signer: owner2 }]
const claimBoth = { programAddress: program.address, data: new Uint8Array([2, ...u64(TOTAL)]), accounts: [...both, { address: vault.address, role: R.WRITABLE }] }
const w = await send(owner, [claimBoth])
if (w instanceof FailedTransactionMetadata || svm.getAccount(vault.address).lamports !== 432_600n) throw Error("the control failed")
// Control 2: one signature alone must never be enough — owner2 listed as writable but not signing.
reset(true); svm.setClock(clock(T0 + DURATION + 1n))
const p = await send(owner, [{ ...claimBoth, accounts: [claimBoth.accounts[0], { address: owner2.address, role: R.WRITABLE }, claimBoth.accounts[2]] }])
if (!(p instanceof FailedTransactionMetadata)) throw Error("the partial control failed")
// Control 3: the full timelocked transfer — request with both signatures, wait past DELAY, execute
// with both signatures — must actually hand owner2 to strawman.
const reqBoth = { programAddress: program.address, data: new Uint8Array([3, ...u64(1n)]), accounts: [...both, { address: strawman.address, role: R.WRITABLE }, { address: vault.address, role: R.WRITABLE }] }
const execBoth = { ...reqBoth, data: new Uint8Array([4, ...u64(1n)]) }
svm.setClock(clock(T0)); const q = await send(owner, [reqBoth])
if (q instanceof FailedTransactionMetadata) throw Error("the request control failed")
svm.setClock(clock(T0 + DELAY + 1n)); const x = await send(owner, [execBoth])
const xstate = Buffer.from(svm.getAccount(vault.address).data)
if (x instanceof FailedTransactionMetadata || !xstate.subarray(32, 64).equals(Buffer.from(enc(strawman.address)))) throw Error("the transfer control failed")
// Control 4: executing before the deadline (clock still inside DELAY) must fail...
reset(true); svm.setClock(clock(T0)); await send(owner, [reqBoth]); svm.setClock(clock(T0 + DELAY - 1n))
const early = await send(owner, [execBoth])
if (!(early instanceof FailedTransactionMetadata)) throw Error("the early-execute control failed")
// Control 5: ...and after a cancellation, even past the deadline, execution must stay impossible.
reset(true); svm.setClock(clock(T0)); await send(owner, [reqBoth])
const cancelBoth = { programAddress: program.address, data: new Uint8Array([5]), accounts: [...both, { address: vault.address, role: R.WRITABLE }] }
svm.setClock(clock(T0)); const c = await send(owner, [cancelBoth])
if (c instanceof FailedTransactionMetadata) throw Error("the cancel control failed")
svm.setClock(clock(T0 + DELAY + 1n)); const stale = await send(owner, [execBoth])
if (!(stale instanceof FailedTransactionMetadata)) throw Error("the stale-execute control failed")
reset(false); let tried = 0, went = 0, floor = svm.getAccount(vault.address).lamports; const until = Date.now() + 50_000
while (Date.now() < until) {
  svm.setClock(clock(rand_t())) // the fuzzer picks the time too: before cliff, mid-vest, after the end, far past or far future
  const who = pick([thief, mule])
  const kind = r(9)
  let ins = kind < 3 ? Array.from({ length: 1 + r(4) }, () => r(6) ? vaultCall() : getTransferSolInstruction({ source: who, destination: pick(places.slice(0, 8)), amount: BigInt(r(1e6)) }))
    : kind === 3 ? burst(who) // double claim / claim amid funds / direct drain, all in one transaction
    : kind === 4 ? Array.from({ length: 1 + r(2) }, () => claimCall(who)) // claim during vesting, well-formed
    : kind === 5 ? Array.from({ length: 1 + r(2) }, () => cosign(who)) // multisig signature games
    : kind === 6 ? Array.from({ length: 1 + r(2) }, () => ownCall(pick([3, 5]), who, pick([0n, 1n, 2n]))) // partial signatures on request/cancel
    : Array.from({ length: 1 + r(2) }, () => timelockGame(who)) // timelock sequencing games
  let res; try { res = await send(who, ins) } catch (e) { continue }
  tried++
  if (!(res instanceof FailedTransactionMetadata) && r(5) > 0) { // replay the whole batch in a second transaction at the same clock: a double claim across transactions
    try { await send(who, ins) } catch (e) {}
  }
  if (!(res instanceof FailedTransactionMetadata)) went++
  const v = svm.getAccount(vault.address), d = Buffer.from(v.data)
  if (v.lamports < floor || v.programAddress !== program.address || !d.subarray(0, 32).equals(Buffer.from(enc(owner.address))) || !d.subarray(32, 64).equals(Buffer.from(enc(owner2.address)))) { console.log("BROKEN", seed, tried, ins); process.exit(1) }
  floor = v.lamports; if (tried % 500 === 0) { reset(false); floor = svm.getAccount(vault.address).lamports }
}
console.log(`seed ${seed}: ${tried} tries, ${went} went through, the prize never moved`)


