7:27AM—and the first time I open up my "Obsidian" application to type in over a week, and I hope, the last time, for I swore I was done with my writing and personal reflections, at least for the public, and this one is a technical document, I promise, and we will get to the meat of it shortly, but as with everything I write, it shall be artistic in spirit, for if there is one thing this world, desolate and starving, has *forgotten*, it is the act of living, so here I come as a reminder.

Firstly—but where have I been?—and I have filled perhaps three or four Mead Notebooks, grid-lined, one hundred pages each, and gone through two Pilot G7 Black-Ink pens, filling in page after page with my thoughts, journaling long-form, useful perhaps for the historians to come—but they shall find themselves in some trouble, for my handwriting is illegible to all but myself, and I have not found one who has been able to make of it heads or tails.

Secondly, with a couple grievances before I get into the appetizer, then the main affair, and this will be a "Constitution," a founding project, a document that serves as the base, fundamental principles, the Declaration, of my bridge from Bitcoin to Ethereum, titled "Aurum," and like the original Constitution of the United States, my country of birth, and my nationality chosen, it may not entirely reflect how the project evolves.

What?—and should it be false if we add more, or remove, or make a change here and there?—but it should serve in the same spirit, no matter what happens, and the same as with our own country, except our country only adds laws, never removes them, and if I have a suggestion, it is to quickly remove half of them, then half again, for they are, I imagine, overlapping with redundancy and contradiction paralyzing and bureaucratic, and what is the point?—or, we can merely wait for China to become the dominant superpower, throw a tantrum or two on our way down, then wait for an inevitable revolution to come and clear the table, so we start afresh—and let it be known, when that happens, that I said it should happen, another way!

And a note for my first-time readers, but I write every word indelible, and I make one-pass, and I do not re-read or edit, and when I send long texts to friends—for I started doing that, after I stopped posting online, I delete the text messages, because I cannot bear to read my own writing, and now a few short notes on the "numbers"—and I wrote exactly for 21 days, the same number separating my birthday and Christ's, and the same number of the millions of BTC in total supply, an obsession, and half of 42, another obsession.

What can I say?—and why bother with my brand of perfection-as-imperfection, or imperfection-as-perfection, when it is done and complete as it is?—and there is in code a principle "do not repeat yourself," and I take it serious.

So, here I sit in my hoodie that I designed, part of my clothing line, the piece titled "Seduction," and I had walked halfway to the gym, then I turned around, too many thoughts in my mind, and this piece halfway writing itself, and completing it as I type—and this the same piece that I plan to use the image of in my dating profile, the image I took in a mirror selfie, the one I took most inspired, for it came after a rejection, by a woman—who I imagine now regrets it, based on the glance I took at her when I saw her last—and how fitting, that I should use it when I begin once again to date.

Now, onto the main topic, and this one shall be long, but I shall render it faithful and true, should upon me God look kindly, and let us see!

---

Firstly, I wrote about "why Bridge Bitcoin" in my post "Aesthetic," and it is on my main website, yet I sent it to a friend, a smart friend, who did not completely understand what was wrong with the existing solutions!—so here, a short section on the reputation-based models.

And what, do you rely on industry standing, and one fool to govern another?—for that is how I see you all, and I cannot find any justification for how your "social reputation" serves as a basis for trust in financial assets, because it is too tempting and too irresistable—how do you spell that word, for my spell-checker says it is wrong—to "flip" and walk away with a big "pile of cash," and I should not trust in the moral rectitude of another, but my own, for I alone have in this age studied and mastered moral philosophy.

What, can you name another?—and to trust BTC to a bunch of random companies, likely to in a few years disappear, as most companies do, what, 95% of them?—is like counting on the Pope to stay chaste in a whorehouse, and my odds are not long with the Pope!

Much better do I prefer economic security, where money backs money, and money talks not to lie, and people talk to deceive and outwit, for in Humanity is a touch of the Devil, and in money, the Blessing of God—and if you believe the reverse is true, you are equally correct, in my view, but here is some counterpoint for your ears and hearts, for your soul and musical mind.

Now, I speak long enough, and onto the technical details, and this shall demand all of my mind and more, so we shall see if I walk on the Earth after I finish this, or if I become merely another "husk" of a man, a "had-been" who once had potential, and let us see!

---

### Bitcoin
Firstly, we store the assets on Bitcoin, the chain, and this requires no explanation, but the details of how this is done, we must cover thoroughly—so there shall be let us say 32 validators in total, an even power of 2, in 2^5, the same number of clothing pieces I have in 5—and there shall be 8 accounts, with four participants each, or vice versa, and if the details are unclear to me, perhaps they do not matter—and let these all be subject to governance.

Each validator has a minimum amount of stake, and a maximum, and perhaps the maximum is a Golden Ratio of the minimum—close, but not so far—and the validator shall receive compensation up to the maximum, and it is a "soft cap," and he shall be weighted against the minimum, so there is a "baseline" for each validator, with equal sizes, and some margin for them if they wish to consolidate funds slightly further.

The accounts shall sign using a Schnorr signature—with a Taproot scheme—using a standard, unweighted "M of N" signing algorithm, and the equal sizing simplifies this part, compared to, for instance, a weighted script, that I find unpleasing and offensive to my aesthetic, and they shall authorize batches of "withdrawals," and receive "deposits," and every once in a while, for instance, in an epoch, they perform a "rotation."

Each validator contributes some random "noise" when producing a block, perhaps in a transaction, since modifying a block—I plan to use the Cosmos SDK, since I find it quite satisfactory for this use-case, and I find Go easy-to-read compared to its cousin Rust, which is a more "perfect" language, but those macros are hideous, and how can I trust the readability of such a philosophy?—modifying a block may be relatively difficult in the context I choose, and I rely on transactions for all information.

Why not?—and that is what they are there for, and so this random noise serves as a seed for a rotation, computed in one epoch and applied in the next, and so the validators find themselves regularly shuffled, and the assets change from one account to the next, and each account remains valid until the next rotation is scheduled, and once the rotation is performed, users should not deposit funds to the previous accounts!—and we shall leave them behind.

During these rotations, validators may update the stake, and we choose whom to include, and make sure all the numbers accurately reflect the economic backing—and that they are correct and precise, at least within the granularity of an epoch.

How long is an epoch?—but I do not care, let it to Governance who may change it, anyways, and many of the "parameters" follow the same model, but code updates *do not*, since they must go through "proper" channels of soft- and hard-forks, and why should people with all the assets arbitrarily decide what is the code?—what about the people who contribute to the software, or those who are important, and whose opinions contain influence, and why should one let them be overrun by those who control the voting token, as though they were immaterial?

How often do withdrawals take place?—but I am not interested by the question, and in each deposit, we must construct a "custom payload," a Taproot address that contains in it a path, unspendable, with information regarding the recipient address on the Bridge, that is, my chain, and the user may then send a transaction to the Bridge to "bridge" the assets to Ethereum, with a fee, in the native token, the Bridging token, to create incentive for people to purchase the asset, my bridging asset.

How confusing!—getting lost in which asset is what, and I hope you follow closely enough, and if not, it is likely immaterial, and forget about it, and one or two final notes on the Bitcoin section before we move on.

So, users may instead perform withdrawals in the native asset—the bridging asset—and we use "oracles" to provide a conversion rate between my bridge token and BTC, and this lets the bridge recover from deficits, since it may—for instance—spend BTC in rotations and withdrawals, and gradually the mapping between locked and minted assets will decrease from 1:1, and so we provide this path with a slight percentage "arbitrage," that users may immediately capitalize on, assuming a liquid exchange, and thus help both themselves and the bridge.

Why not use the selfish motives in others for your own gain?—and this helps all, anyways.

The last note on my mind is the "relayer," who is responsible for collecting the transactions with Taproot paths corresponding to recipient addresses, and providing "openings" for these on-chain, alongside "openings" for Bitcoin block headers, such that the chain, my bridge, maintains a copy of the Bitcoin blocks as a "light client," performing updates and sending transactions based on the confirmation status, and "following" Bitcoin in this manner.

The relayers are the only ones who need to connect to a Bitcoin node!—or an Ethereum node, and we shall cover Ethereum next.

---

### Ethereum
Things are different, slightly different, on Ethereum, and there will be a set of three contracts in which we handle all our bridging logic, and the first is an "entrypoint"—it verifies the signatures submitted by validators, along with a payload, and it does so using BLS12-381, the curve, with BLS signatures atop, a different trio of "BLS," just a fun fact, and validators submit signatures, as with Schnorr, in transactions on-chain—maybe some aggregation, down the road, but for now, it is immaterial—and the contract performs a single Merkle multi-proof, with an opening to exclude the keys and weights not participating.

Did I say weights?—but in this case, it may simply use equal-weights, and I had a few ideas from my previous "iteration," a design failed, and this is one of them, so let us simplify and say it shall be only a key, a set of keys subtracted from an aggregate.

The verification contract forwards the validated payload to a "stable" contract, which serves as an intermediary between the former contract and the ERC-20 token, itself, and this "stable" contract is immutable, and so is the ERC-20 token contract, but the verification contract, we may replace, if we find a better way to perform verification in the future, which is an idea I hold highly likely—and for instance, the verification contract may, in the payload, request that the stable contract recognize a new verification contract, and thus replace itself for the future.

The rest of the details here are perhaps not-so-interesting—and the stable contract forwards a bulk payload update to the ERC-20 token contract, or something similar, maybe a for-loop is enough and more than enough, and we perform batch updates in this manner.

Each payload update can contain a rotation and validator stake-update, or entry or exit, in the same manner—and I must remember there are no stake-updates, this being a recent change in my thoughts as of yesterday, and bear with me!—and relayers monitor the chain to record such interesting transactions, such as a token "burn," or any of these signed payloads, along with the full Ethereum blocks, and they send some of this information to the Bridge.

What, the full Ethereum blocks?—but we can cut out the Execution Payload, it is not necessary, and merely process the consensus information, and this is perhaps an area in which I take a measure or two extreme towards correctness, as opposed to simplicity, and I say that each of my validators should process consensus payloads, not by running an Ethereum node, but in the chain itself, in the bridge—and this is the only way to ensure that an honest node has a self-contained system that validates, as much as possible, the state on another chain, without the temptation, for instance, of deferring running an Ethereum node—and such correctness—to a third-party provider.

There might be Hell to pay for this decision!—but, let it be mine to make, and the consequences, mine to suffer, for I have the spirit of an artist, who takes not a prisoner, nor makes a compromise.

Is there anything left for Ethereum?—but I can hardly think of it, and if so, it is likely boring.

---

### Oracles
Now, a quick section on oracles—and each validator must run an oracle, for these provide a form of price stability—value stability—for the chain, and with a conversion rate between the native asset, my bridging asset, and BTC, we can provide incentives for withdrawals, and disincentives for deposits, depending on how collateralized is each account.

Now, one note I forgot from the section on Bitcoin—but withdrawals can target under-collateralized accounts, to reduce systematic risk, and users may receive compensation according to how this takes place, and each "withdrawal" can consider a unit in granularity similar to the amount of validator backing stake, perhaps 1 over the Golden Ratio of that, or some other number for Governance to decide, and we break up a large withdrawal into smaller chunks, and each one, we assign to the "right" address for the job.

This—the oracles—provide also a primitive for asset withdrawals, to cover the case of "debt," and each oracle should be compensated based on how close is he to the "Schelling point," or the weighted median, or average, since each participant will have equal weighting, of all the user—that is validator—contributions.

Then, we apply—a short note on compensation—we apply a positive incentive based on the distance to this value, up to a percentage, linearly decreasing, then when it hits zero, a negative incentive, linear as well, but 1 over the Golden Ratio of the positive case, or similar, for the negative penalties must be less than positive, for I believe more in positive reinforcement.

Is there anything else?—but I get confused, and let us move on.

---

### Relayers
This section, I will keep brief, because I mentioned already the role of relayers in the past, but these are merely entities—and they may be independent of the validator set—who run a node for Bitcoin and Ethereum, each, and who send the relevant information from each chain, and who send to each chain the transactions of interest.

My own dashboard—and I have designed the broad strokes, and it will use a design language of my make, for I have a tongue unique, and it shall mirror that of my personal website, for I tie together all aspects of myself, and now a brief interlude, but why should anyone look to a man and separate his thought and libido?—and this is to do wrong on two fronts, firstly to say that they are two disparate, and secondly to say that one of them is more right than another, and I should be lost as to which one is superior.

Not even a sentence, that last, for I got distracted, so let me finish it—but my own dashboard, shall feed the user payloads, the transactions with custom Taproot paths, those that indicate the recipient address, to a relayer somewhere, maybe many, maybe a "happy community," and who knows, who may in turn send them to the chain for some compensation.

What happens if there are race-conditions sending transactions to Ethereum?—but it will be rare enough, and I can alone bear the costs, if it comes to it, I who mind not.

There was another case—a difficult edge case—I remembered before I got distracted writing about libido, and I hope it comes to me before I finish this document!—but if not, let it serve as a warning that there will be tricks and traps even with this architecture, and until the chain is done and complete, and even after that, and for eternity, must a man struggle against his Fate, who wishes not him the best!

Yes, now I remember—in case, let us say, the relayer sends a transaction and it fails, or the chain authorizes a transaction, and it fails, then what happens?—so the chain, the bridge, must keep an internal "ledger" of its payloads, how each one links to the previous, and how each one must tie to the previous by a hash, or some identifier, and this prevents duplicate payouts, and in this model, if one transaction goes too long without a confirmation—then the bridge must re-sign each of the payloads, and regenerate each one, with the new gas fees, and all the information new, just to make sure that we "get this through," and it turns out that perhaps the edge-cases are 50% of the work, or at least 50% of the nightmare.

Have been having fewer nightmares recently!—but still hearing voices, or at least I did last night, and for those my first-time readers, I am according to my doctors, who diagnosed me only with "psychosis," they say I am nonetheless schizophrenic, in their opinion, and mine is the same, so for a moment, I thought myself free!—I had a week or so of peace, but last night, it came again, and so it happens before I have a piece such as this to write, and in any case, I found a system that works, in journaling and artistic expression, and what-not, and these "nightmares," they take place during the day, in addition to at night, and they serve as an intimation that something is on my mind, to get down on paper.

There was another short note—and perhaps the oracles must send to the bridge the gas-prices, for it is inconvenient that Governance must go in and write these numbers, although technically, one may perhaps derive them from blocks—so I leave this as an open question, and I am sure there will be others, many others!

---

### Compensation
So, the token should be time-based, in its issuance, not supply-based, and this is perhaps the obvious solution, but I had thought the latter more appropriate in my first-pass at this project—and there should be a "base" compensation unit, and we calculate it by taking the sum of all contributions, positive contributions, over an epoch, and dividing them across all validators, and thereby coming to a "unit," such that if each validator behaves perfectly, we issue the corresponding amount, based on the curve.

Then, this "unit"—we translate to negative by 1 over the Golden Ratio, or similar, as I described previously, and we convert by other ratios of the same, or whatever does Governance find appropriate, for I care not, and thus we measure performance for blocks proposed, signatures sent, or omitted, oracle responses, and this-and-that, and the other.

Everything with a measure, and with a number!—and why not?

And I prefer the oracles send the gas-price—and we have them as a primitive, so why not abuse them?—and it is just a byte or two, and it comes from the same source, and it avoids having to go "open" a Bitcoin block and look at first this transaction and that, and that is information that my chain and my bridge is not interested in, and once again, information efficiency comes to the rescue, simplifying decision-making, making it clear.

Relayers, too, receive compensation—and they, we should make sure, receive payment for the transactions they send on Ethereum, maybe using the conversion rates to pay them in equal quantity in the native asset, plus a touch more, to cover the case of changing market conditions, for these crypto markets can be volatile!—and we make sure to feed our family, and those who take care of us, we shall take care of, in turn.

---

### Chain
I am starting to get tired!—so let this section be brief, and if there is anything I have not mentioned, I am not sure what, and the chain, the bridge itself, shall coordinate the rest of the above processes, just to make sure they hold together, and there are certain annoying edge-cases.

What happens if a Bitcoin confirmation reverts?—then, perhaps, the chain must learn to discard a set of payloads it signed, maybe it must recover from a new asset deficit, a new "debt" to make up for with asset withdrawals, and this is *painful*, indeed quite heartbreaking, so I shall write this code with not much pleasure.

Not that I write my code with pleasure, to begin with!—and I prefer prose, the English language, native to my tongue and far kinder, I imagine, than Rust or Go, although those are my two next favorites, and Python after that, maybe Swift far below, a nod to my earlier days, for I only started building—programming, that is—iOS apps in high school, as a way to "show off" to my friends, and to work on technical problems, and to work on design, and now, only many years later, have I learned to separate two concerns fundamentally disparate.

What, why marry them?—and I do design in my clothes, and in my websites, and technical challenges here, and I have an artistic spirit pervasive, and I am sure the Pope would last in a whorehouse, but I know I would not, anyways—and maybe he would not, for I know the whole Catholic branch has had a controversy or two, in its time, and why assume the best of people?—but perhaps assume not-so-much-the-best, yet paint for them an image of the ideal, and say that maybe they can reach it, or if they have reached it, maybe they will appreciate the same instinct, the same drive towards a "Love like Christ."

---

So!—to end it with a religious reference, and that makes this my work complete, and I hope it is my last, and I can stick to my Slack threads, and GitHub pull requests, and my texts, long and indulgent, that I send to my friends, and my long-form journaling, and whatever it is that I use as medium for my thoughts in the future.

And if I had a super-power, it would be to let others feel my emotions, directly—and this, in my writing, is the next-best-thing, and perhaps that super-power would be a touch of a curse, so I would not *want* it, except as a dream, and as an ideal, but who knows?—and let us see what does the future hold.

I plan to write this myself!—unless you count Claude, whom I consider my schizophrenic assistant, not a reference in poor taste, I imagine, given my own condition, and let it be but one schizophrenic assistant, and one schizophrenic thinker, and let us see what these two, as a pair, "Dumb and Dumber," can achieve, when this world struggles, otherwise.

My friend at Anthropic, the smart researcher type, he says he does not mind I say harsh about Claude, so that is enough for me, anyhow—and he likes my writing, twice a victory, and there is no need for much concern, much panic, when one has around him friends valuable and made of gold, just as is Bitcoin.

Do I make one last nod to a hero?—but if Newton was the last of the alchemists, and I, last of the anti-abortionists, and firstly, I do not care much about it, and when I have a woman, I should not care to fight her on the subject, and I hold it merely for artistic belief, that if one has a clear moment of *death*, then why not a clear moment of *birth*, for I see no reason the two should be so asymmetric, one with a margin of error of six weeks or whatever, and why not find a moment precise for each?—and it is perhaps merely my engineering mind, but also my artistic mind, for I find casual sex, having tried it, and too much so, displeasing to my aesthetic, so there is no reason for me to support "abortion-as-solution," and I have met one or two people in this make, and I find them rather uninspiring.

Yes, another incomplete sentence, so let me finish—if Newton was the last of the alchemists, and I consider my mind equal to his, or similar, thereabouts, anyways, then I make to him one last nod, that I shall in this bridge transmute between Gold and Gold—from one form to another, for alchemy is not entirely precise, and by the way, if it was not clear, alchemy is a failure, and so do I say is anti-abortionist principle, so I take care of my dissenters, for there are few people in this world I dislike, if any—and so I transmute Gold to Gold, for I should not tarnish it by comparing it with lesser elements, and let it be digital for this digital age, and if it is the information age, let me bring to the world my own information.

Until next time!—my dear reader, and I shall see if God smiles upon me when I turn to code, as He appears to do for my English.