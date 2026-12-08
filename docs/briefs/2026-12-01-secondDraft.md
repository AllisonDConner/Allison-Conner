1.  **Identify and explain the challenge**: what it is, who it affects, and why it is a problem now rather than in general

> **First my interpretation**:
>
> The challenge is the ease, frequency, and effectiveness of cyberattacks on systems in the internet of things. Looking at the recent attacks on refrigerators connected to the internet.
>
> This problem affects everybody. It increases costs for businesses and governments through a need to increase security and in response to the damage caused by these attacks. These costs are passed down to consumers through higher costs for items and services. The cyberattacks against the refrigerators worldwide has destroyed huge amounts of perishable foods.
>
> AI has lowered the barrier for committing cyberattacks to machine connected to the internet. The return on investment on cyberattacks has now lowered to a point that they have become much more prevalent and need to be addressed.
>
> The problem has a right now element because of the increased number of things connected to the internet. This combined with increased access to AI to do cyberattacks creates the environment for more attacks and more chaos from compromised appliances and machines.
>
> According to Claude:

The challenge is that it's getting cheaper and easier to attack internet-connected equipment that keeps physical goods safe. Meanwhile the incentives to secure that equipment are weak and point the wrong way. The refrigerator attacks are the clearest recent example.

**What the challenge is**

It's a mismatch between who decides how secure a device is and who pays when it fails.

- **Makers decide.** Equipment makers set the security level and decide how long to keep sending updates.

- **Others pay.** Store owners, shoppers, patients, insurers and governments absorb the losses.

- **The fridge attacks show the gap.** The controller maker said most of the units hit were models it no longer updated, or newer models that never got the fix. The attackers used no new technique. They walked through a known flaw: a flaw in the controller's login check that lets an unauthenticated user past the password prompt.

So the problem isn't really a technology failure. It's an incentive failure: security is under-supplied because the people who could fix it don't bear the cost of leaving it broken.

**Who it affects**

- **Small retailers and butchers.** They're hit hardest because they have no security staff and thin margins. In the second wave, small shops and butchers were caught as well as chains. One Belgian butchery owner found that refrigerator temperatures had climbed as high as 18°C.

- **Health systems.** The same kind of attack reached French blood labs, US military bases, and grocery chains across 11 nations. Here the loss is safety, not just money.

- **Consumers.** They pay through thrown-out food, shortages and higher prices once insurance and security costs are passed on.

- **Insurers.** One flaw hitting thousands of sites at once means correlated losses, which are much harder to price and absorb.

- **Governments.** They carry the costs of incident response, regulation and defense, especially when attacks look politically motivated.

- **Device makers.** In the short run they gain from selling replacements, but they face reputational damage and new legal liability.

**Why it's a problem now**

None of this is new in principle. Hackers recruited a refrigerator into a spam botnet back in 2013–14. What has changed is several things at once.

1.  **Attacks now destroy physical goods instead of borrowing computing power.** In 2014 the fridge was just one of many devices sending spam, and the owner barely noticed. In 2026 attackers set controllers to setpoints of 110°C and 150°C, wiping out stock and threatening medical supplies.

2.  **Attacks now run at scale across borders.** France's first wave hit about 700 supermarkets. The second spread to at least a dozen countries within weeks, because many companies rely on the same few vendors' equipment.

3.  **The cost of attacking is falling.** AI tools make it cheaper to scan for exposed devices, find known flaws and run attacks at scale. I haven't seen evidence that AI was used in these particular attacks, so this point is about the general trend, not this incident. Even so, it means more groups can afford to attack low-value targets like fridges, just to cause disruption.

4.  **There's a backlog of old, unpatched equipment.** Years of connected devices are still in service after their makers stopped updating them. Before the second wave, more than "1,700 instances of the affected Danfoss software were exposed to the internet."

5.  **Geopolitics gives attackers a reason.** Pro-Russian groups claimed the supermarket attacks on November 4, though investigators couldn't verify the claim. Food systems are now seen as a target for political pressure, not just a place to make money.

6.  **Regulators are acting right now.** Europe's Cyber Resilience Act came into force on September 11, 2026, and US agencies issued warnings on Nov. 5. How the rules shift the cost of security onto makers is being decided in the next year or two, so this is when the economic analysis matters most.

**In one sentence**

The cost of attacking connected equipment is falling. That equipment now controls food and medicine, and the companies that set its security don't pay for its failures. The fridge attacks show the cost of that gap is now physical, cross-border and immediate, at the moment governments are deciding who should pay for it.

Sources:

- [<u>Help Net Security: Hackers abuse refrigeration controllers</u>](https://www.helpnetsecurity.com/?p=390739)

- [<u>Sagnik Bhattacharya: Secure refrigerator from being hacked</u>](https://sagnikbhattacharya.com/blog/secure-refrigerator-from-being-hacked)

- [<u>TechBytes: The fridge hacking spree</u>](https://techbytes.app/posts/the-fridge-hacking-spree-is-an-internet-of-things-wake/)

- [<u>Cybernews: Who's behind the wave of refrigerator hacks</u>](https://cybernews.com/security/europe-supermarket-refrigerator-hacks/)

- [<u>Privacy Guides: European supermarkets face another wave</u>](https://www.privacyguides.org/news/2026/11/04/european-supermarkets-face-another-wave-of-refrigerator-cyberattacks.md)

- [<u>Notizie.it: Protect your connected fridge</u>](https://www.notizie.it/en/5-essential-measures-to-protect-your-connected-fridge/)

2.  **Link it to the course's economics**: micro (elasticity, market structure, incentives, who captures what), macro (growth, fiscal and monetary policy, trade), or both

> **First my interpretation**:
>
> This issue connects to both micro- and macro-economic issues.
>
> Using AI has lowered the barrier to entry for cybercrimes. You no longer need to know about computer systems to cause damage or extort money from businesses. This means that the cost of doing these attacks have also gone down so attacks don’t need to make much money to have a useful ROI.
>
> Micro: The financial incentive for cybercrime has gone down as the cost of entering the market have dropped precipitously. It is elastic. As the cost of the attack has gone down and the number of attacks goes up.
>
> Marco: Increasing cyber attacks affects trade and growth.
>
> According to Claude:

The refrigerator attacks are real, but I haven't found any reporting that ties them to AI. So the clearest economic reading is that AI makes attacks cheaper, and these incidents show where the cost of insecurity ends up. Here's how that works at the micro and macro level.

**What actually happened**

- **Wave 1, 11–12 October 2026:** hundreds of supermarkets in one country were hit, about 700 according to that country's government. That country was France.

- **Wave 2, 1–2 November:** at least six more countries were hit, with reports from several others in the days after. This time small shops and butchers were caught as well as chains.

- **How it was done:** Investigators believe the attackers most likely got in through CVE-2026-25085, a flaw in the controller's login check that lets an unauthenticated user past the password prompt. In one documented case, two admin sessions read the settings of 31 devices and then made 743 changes, including setpoints of 110°C and 150°C.

- **Who was hit beyond grocers:** French blood labs, US military bases, and grocery chains across 11 nations.

- **Who did it:** Nobody has been shown to be behind either wave. When two self-styled hacktivist groups claimed them in early November, investigators said the claim could not be verified.

- **The key detail for economics:** The controller maker said most units hit were models it no longer updated, or newer ones never given the update.

**Microeconomics**

**Incentives and externalities.** This is a textbook negative externality. The controller maker set the security level, the supermarket bought the device, and the losses fell on third parties: spoiled stock, insurers, shoppers, and blood-bank patients. When a vendor stops issuing updates for old models, it saves money while the risk stays with the people who own the devices. Security is a "credence good": buyers can't see it at the point of sale, so they won't pay a premium for it, and the market under-supplies it.

**Market structure.** A few controller vendors serve a fragmented market of retailers. That concentration has two effects. One vulnerability becomes a weakness across a whole sector, which is why one flaw could hit 11 countries. And large chains with IT staff got through better than the butchers and small shops, which have no security team.

**Elasticity.**

- **Supply of attacks:** AI is making the supply of attacks more elastic. Scanning for exposed devices, writing exploits and scaling up attacks gets cheaper, so a small payoff (disruption, propaganda) is enough to justify an attack.

- **Demand for security:** Firms barely responded before the attacks because the risk felt remote. After a visible shock, demand for security services, patching and segmenting cold-chain networks rises sharply.

- **Food:** Demand for chilled food is price-inelastic, so short-term spoilage and supply gaps tend to show up as local price and availability pressure rather than people buying less.

**Who captures what.**

- **Winners:** cybersecurity vendors, insurers (higher premiums after the attacks), refrigeration technicians, and vendors selling replacement hardware. Ironically, that includes the companies that stopped updating the old models.

- **Losers:** small retailers, who absorb lost stock and downtime, and end consumers, who pay through prices and premiums.

- **Attackers:** they capture political or strategic value at almost no cost, and AI pushes that cost down further.

**Macroeconomics**

**Growth.** One fridge attack is a rounding error for GDP. The macro effect comes from two places. First, a permanent "security tax": spending that protects existing output rather than adding new output. Second, slower take-up of connected devices if trust erodes, which costs some of the productivity gains AI and connected devices promise. Rebuilding destroyed stock does show up as GDP, but that's the broken-window fallacy: it isn't real welfare.

**Fiscal policy.**

- **New spending:** cyber agencies, incident response, and possibly help for small firms. In the US, federal agencies warned on Nov. 5, 2026, that malicious hackers are targeting unpatched and internet-accessible commercial refrigeration and cold chain monitoring systems.

- **Regulation as a substitute for spending:** Europe's Cyber Resilience Act came into force on September 11, 2026, and requires companies to report exploited vulnerabilities within 24 hours. Making firms bear the cost of their own security pushes the externality back onto producers, which is cheaper for governments than subsidies.

- **Defense:** attacks that look state-linked turn cybersecurity into a defense budget line.

**Monetary policy.** Central banks normally look through one-off supply shocks like spoilage. The real risk is if cyberattacks become a frequent, correlated supply shock across food, energy and logistics. That adds to inflation volatility and makes central banks' forecasts harder. Insurers' ability to absorb losses also becomes a financial-stability concern if losses arrive all at once.

**Trade.**

- Attacks crossing 11 countries through one vendor's product show that cyber risk travels through traded goods.

- Expect more "trusted vendor" rules, security certification requirements and possibly origin restrictions on connected equipment. These act as non-tariff barriers that favor large, compliant suppliers.

- The global cold chain is the infrastructure behind trade in food and medicine, so its weaknesses are now a trade-policy issue.

**The bottom line**

The fridge attacks used no new methods and old, unpatched devices. AI's role is in the general trend, not these specific incidents. It drives the cost of attacking toward zero, while security costs and losses keep landing on device owners and the public rather than on the companies that make the devices. That gap between who sets security levels and who pays for failures is the core micro story. The macro story is the response: a growing security tax, new regulation and fragmenting trade.

Sources:

- [<u>Help Net Security: Hackers abuse refrigeration controllers</u>](https://www.helpnetsecurity.com/?p=390739)

- [<u>Sagnik Bhattacharya: Secure refrigerator from being hacked</u>](https://sagnikbhattacharya.com/blog/secure-refrigerator-from-being-hacked)

- [<u>TechBytes: The fridge hacking spree</u>](https://techbytes.app/posts/the-fridge-hacking-spree-is-an-internet-of-things-wake/)

- [<u>Silicon Report: US agencies warn hackers are targeting refrigeration systems</u>](https://www.siliconreport.com/us-agencies-warn-hackers-are-targeting-refrigeration-systems)

- [<u>Notizie.it: Protect your connected fridge</u>](https://www.notizie.it/en/5-essential-measures-to-protect-your-connected-fridge/)

3.  **Analyze implications**: what the mechanism is doing now, and what it does next under conditions you name

> **First my interpretation**:
>
> The mechanism is the lower barrier to entry through AI use mixed with the increased number of devices connected to the internet making them vulnerable to attack. This increase in attacks and attackers mixed with a much larger attack surface is a recipe for disaster.
>
> It causes chaos in every aspect of people worldwide.
>
> According to Claude:

The mechanism has four parts that reinforce each other:

1.  **Attacks are getting cheaper.** Scanning for weak devices and attacking them is cheap, and AI tools are pushing the cost down further. I haven't found evidence that AI was used in the fridge attacks themselves.

2.  **There's a large stock of old, exposed equipment.** Many controllers are still running years after their makers stopped updating them.

3.  **A few vendors supply most of the market.** So one flaw becomes a weakness across a whole sector.

4.  **Losses fall on someone else.** The makers set the security level; store owners, consumers, insurers and governments absorb the losses.

The result is that cheap attacks cause large, simultaneous physical losses for people who had no say in how secure the equipment was.

## What it's doing now

**1. Shifting costs downstream.** Each wave pushes losses onto store operators. The second wave hit small shops and butchers as well as chains, firms with no security staff and thin margins. Their losses aren't priced into the controllers they bought.

**2. Turning a hidden risk into one people can see.** Before October, cold-chain cyber risk was easy to ignore. Since then it's visible, and the market is reacting:

- demand for security services and patching jumps,

- insurers start repricing or excluding cyber-physical losses,

- some operators disconnect their equipment or add manual overrides. Going back to "dumb" equipment is a rational response.

**3. Pulling in governments.** US agencies warned on Nov. 5, 2026, that hackers are targeting unpatched and internet-accessible commercial refrigeration systems. Europe's Cyber Resilience Act took effect in September and requires companies to report exploited vulnerabilities within 24 hours. The cost is starting to move back toward makers, but only partly and slowly.

**4. Favoring larger firms.** Big chains can afford security teams and stockpiles; small operators can't. Each wave quietly pushes the industry toward consolidation.

**5. Raising the political payoff.** Hacktivist groups claimed the attacks, though the claim hasn't been verified. Either way, the attacks showed that food systems can be used for coercion, and that invites copycats.

## What it does next, under five named conditions

### A. Nothing changes: no liability shift, slow patching

- Attacks repeat in waves and spread to similar systems such as HVAC, pharmacy storage and water treatment controls.

- Insurers write cyber-physical losses out of standard policies, so operators carry the risk themselves.

- Small retailers face recurring losses, and some exit or sell.

- The economy pays a permanent security tax: money spent protecting existing output instead of growing it.

- Uptake of connected equipment slows, and some of its productivity gains are lost.

### B. Makers become liable, through EU enforcement and similar US or UK rules

- Makers now bear the cost of insecurity, so they patch longer, ship safer defaults and sell security as part of the product.

- Device prices rise and cheap connected equipment gets scarcer.

- Large vendors that can afford compliance gain market share, which raises concentration but lowers risk.

- There's a vulnerable transition period. Rules cover new products, but the old installed base stays exposed for years unless retrofits are required or subsidized.

- Net effect: lower losses over time, at the price of higher equipment costs and less competition.

### C. AI-driven offense outpaces defense

- The cost of attacking keeps falling faster than the cost of defending, so small, unprofitable targets become worth hitting purely for disruption.

- Attacks happen more often and hit many sites at once. That's what breaks insurance markets: losses stop being independent and become catastrophic.

- Pressure builds for a government backstop, modeled on terrorism reinsurance schemes.

- Macro effect: recurring supply shocks in food and medicine. Inflation becomes more volatile, and central banks can no longer treat these shocks as one-offs.

### D. AI-driven defense catches up, through automated scanning, patching and anomaly detection

- The cost of defending falls too. Attacks don't disappear, but fewer of them succeed.

- The advantage goes to whoever can deploy AI defense. That's large firms and vendors, unless security is bundled as a cheap managed service for small operators.

- If it isn't bundled, the gap between big and small firms widens even while total losses fall.

- This is the best case, but it depends on defense reaching the old installed base, not just new equipment.

### E. Geopolitical escalation: confirmed state backing or wider hybrid warfare

- Cold-chain attacks become a tool of pressure between states.

- Trade restrictions follow: trusted-vendor lists, certification requirements and origin rules for connected equipment. These work as barriers that fragment the market.

- Defense budgets take on cyber resilience for civilian systems.

- Supply chains for connected equipment split along political lines. That raises costs but reduces single points of failure.

## What decides which path we're on

| **Signal to watch**                                           | **Points toward**     |
|---------------------------------------------------------------|-----------------------|
| Insurers excluding cyber-physical losses                      | A or C                |
| Enforcement actions or lawsuits against controller makers     | B                     |
| Attacks spreading beyond refrigeration, e.g. to HVAC or water | A or C                |
| Mandated retrofits or subsidies for old equipment             | B, faster             |
| Managed security services priced for small firms              | D, more evenly shared |
| Governments attributing the attacks to a state                | E                     |

## The core implication

Right now the mechanism moves money from small operators and consumers to security vendors and equipment replacement, while the makers who set security levels pay little. What happens next depends mainly on two things:

- **Liability:** whether the cost moves back to makers (path B).

- **The AI race:** whether attacking or defending gets cheaper faster (path C versus path D).

If neither changes, path A becomes the default: repeated waves, a growing security tax, and consolidation driven less by efficiency than by who can afford to survive attacks.

4.  **Propose policy or strategy**, and defend it against the obvious objection

> I propose that important systems must be taken off the internet.
>
> Things like these refrigerators do not need to be connected to the internet at all. They could easily be air gapped. The monitoring systems can still be connected to the internet, although with more security, if they cannot interfere with the operation of the machine it is monitoring. Affecting change to the machines must be done in person and by a human so that this type of attack cannot happen.
>
> I believe that the only way to keep machines safe at the current time is to keep those machines disconnected from the internet. It is time to look closely at what needs to be connected to the internet and widening the surface of attack. Of course there is resistance to disconnecting machines from the internet because it makes maintaining those machines cheaper and easier through remote access.
>
> According to Claude:

I'd make makers pay for the insecurity they create, and cap how much damage any successful attack can do. Preventing every breach is impossible, but limiting the harm is cheap.

**The proposal: secure-by-default plus a duty to fail safe**

There are five parts. Each one targets a different piece of the mechanism from the last answer.

**1. A support-period label and liability for known flaws (fixes misaligned incentives)**

- Every connected controller is sold with a label showing its guaranteed security-update period. That turns an invisible quality into one buyers can compare.

- During that period, the maker is liable for losses caused by known, unpatched flaws it was told about and didn't fix.

- At end of support, the maker must do one of two things: publish the firmware so third parties can maintain it, or push an update that switches the device to a safe local-only mode.

- The goal is to make sure the next wave can't happen because a maker quietly stopped updating models that are still in service.

**2. A duty to fail safe for critical uses (caps the damage)**

- Cold-chain, medical and similar controllers must have safety limits that no remote command can override, enforced in hardware or locked firmware. A freezer should never accept a command to run at 150°C, and alarms shouldn't be mutable remotely without a local confirmation.

- This is the most important part. It accepts that some breaches will succeed and makes them nuisances instead of disasters.

**3. A retrofit program for old equipment (deals with the backlog)**

- A time-limited program to patch, isolate or replace exposed legacy controllers.

- It's funded mainly by a levy on makers in proportion to their exposed installed base, which makes the polluter pay. Small operators get vouchers.

- National cyber agencies keep scanning for exposed devices and notifying owners, using AI on the defense side.

**4. Insurance tied to compliance (deals with correlated losses)**

- Insurers can require basic controls as a condition of cover.

- A government reinsurance backstop covers only catastrophic losses that hit many sites at once, and only for compliant operators. That keeps the market working without rewarding negligence.

**5. Managed security for small firms (closes the gap between big and small)**

- Vendors offering cold-chain equipment must also offer a low-cost managed security service, or a certified third party must be able to provide one.

- Small shops buy security as a service instead of hiring staff they can't afford.

**The obvious objection**

*"This raises costs, kills innovation and entrenches big incumbents. Small vendors can't absorb liability, equipment gets pricier, and the small retailers you want to protect end up paying more. Let the market sort it out."*

**The reply**

**The costs already exist; the policy moves them.** Today they show up as spoiled stock, destroyed blood supplies and rising premiums, paid by people who had no say. Making makers pay doesn't create new costs. It puts them where they can be reduced most cheaply, because a maker can patch a flaw once for thousands of sites, while every butcher would otherwise have to defend separately.

**The market has already had its chance.** Buyers can't judge security when they buy, and the losses fall on third parties, so the market under-supplies it. The evidence is the attacks themselves: the controller maker said most units hit were models it no longer updated, or newer ones never given the update. A market that worked would not have left that much exposed equipment running.

**The liability is limited.** It isn't strict liability for every breach. It covers only known, unpatched flaws during a period the maker chose and printed on the label. Makers that follow a recognized standard get a safe harbor. A maker that wants less risk can offer a shorter period, and buyers can see that and price it in.

**The most effective part is cheap.** Hardware limits on setpoints and protected alarms are basic engineering, not costly research. They remove most of the potential damage at little added cost to the product.

**It works against incumbents, not for them.**

- Publishing firmware at end of support creates a market for third-party maintenance and lets new firms compete on support, not just hardware.

- A common standard with a safe harbor gives small vendors a clear, fixed set of requirements instead of open-ended legal risk. Uncertainty hurts small firms more than rules do.

- Right now small retailers are the ones being pushed out by repeated losses. Doing nothing leads to consolidation too, just through attrition.

**It doesn't add much burden in Europe.** The Cyber Resilience Act already requires companies to report exploited vulnerabilities within 24 hours. This proposal builds on that rather than adding a second set of rules.

**Two secondary objections**

- **"Just go after the attackers."** Attribution is slow and the claimed groups may be state-linked and out of reach. The groups claimed the attacks, but investigators couldn't verify the claim. A policy that depends on catching attackers fails exactly where it matters. Pursuing attackers should continue, but it can't be the main line of defense.

- **"Mandatory fail-safes stop innovation in remote features."** They only cover critical safety ranges. Remote monitoring, efficiency tuning and AI optimization all stay allowed; they just can't move the equipment outside safe limits.

**Why this works under the scenarios from the last answer**

- **If AI makes attacking cheaper faster than defending (scenario C):** hardware fail-safes still cap the damage, so cheaper attacks matter much less.

- **If defense catches up (scenario D):** the managed-service requirement spreads the benefit to small firms instead of only large ones.

- **If geopolitics escalates (scenario E):** open firmware and common standards reduce dependence on any single vendor without banning foreign equipment outright.

The policy holds up under any of these outcomes, which is the main reason to choose it over narrower fixes like liability alone or government subsidies alone.

> Asking more questions:
>
> **“Might one way to mitigate this be to take machines off the internet if they don't need to be connected?”**

Yes. Taking machines off the internet when they don't need to be on it is probably the single cheapest and most effective step available. It also fits the policy from the last answer well. The catch is that "don't need to be connected" is less clear-cut than it sounds.

## Why it works so well

These attacks depended on reachability. Investigators tied them to controllers exposed to the internet, and before the second wave, more than "1,700 instances of the affected Danfoss software were exposed to the internet." Attackers scanned for those devices and logged straight in through a known flaw.

Taking a machine offline cuts out that whole route. It also changes the economics:

- **Attacks stop scaling.** One person, or one AI tool, can scan the whole internet in hours. Reaching an offline machine means physical access or getting inside a specific store's network, which is slow, costly and local.

- **AI loses most of its edge.** Cheap automated attacks rely on finding targets automatically. Offline machines are invisible to scanning.

- **Correlated losses become separate incidents.** One flaw can no longer hit 700 stores in one night. That's the difference between an insurable risk and a catastrophic one.

## Why it isn't simply done already

Connectivity does provide real value, which is why operators connected these machines in the first place:

- **Alarms:** a store owner gets a text at 2 a.m. when a freezer warms up. Ironically, that's exactly what the attackers muted.

- **Food-safety records:** many regulators require continuous temperature logs.

- **Remote servicing:** technicians can diagnose problems without driving out.

- **Energy savings:** remote tuning cuts electricity bills.

So a full disconnect swaps one risk for another: you're safe from attackers, but slower to notice a genuine breakdown. For a blood bank, missing a real failure could be as bad as an attack.

There's also an incentive problem. Each operator connects for its own convenience, while the risk of being part of a mass attack is shared. The private benefit of connecting is higher than the social benefit, so the market leaves too many machines exposed.

## The practical middle ground

The real goal is "not reachable from the internet" rather than "offline". Most of the benefits survive:

- **One-way, outbound-only monitoring.** The controller sends temperature data and alarms out, but accepts no incoming commands. You keep alerts and logs while giving attackers nothing to control.

- **Local control only.** Setpoint changes require someone physically on site, or a confirmation on site.

- **Secure remote access when it's truly needed.** Technicians connect through a VPN or a vendor gateway that requires strong logins, never via a controller sitting openly on the internet.

- **Network separation.** Refrigeration runs on its own network, separate from guest Wi-Fi and point-of-sale systems.

## The limits

- **Offline isn't invulnerable.** A technician's infected laptop or a USB stick can still get in. But those attacks don't scale, which is the point.

- **It doesn't fix the backlog by itself.** Someone still has to find and reconfigure thousands of exposed devices, which is why the retrofit program and national scanning from the proposal still matter.

- **Settings drift back over time.** A technician may reconnect a machine for convenience and forget about it. That's why it works better as the manufacturer's default than as advice to each operator.

## How it fits the policy

I'd add it as a sixth part of the package: **not reachable by default.** Critical controllers would ship unable to accept remote commands from the internet, with remote access as a deliberate, secured opt-in. That moves the decision from thousands of busy store owners to a handful of makers, the same logic as the rest of the proposal.

Combined with hardware fail-safes, you get two layers. Most machines can't be reached at all, and any that are reached can't be pushed into dangerous settings.

> **Further questions:**
>
> “What if the monitoring systems are still connected to the internet but the actual controls to the machines in question are not?”

That's a strong design, and it's close to what security engineers recommend for industrial systems: let the internet read from the machine but never write to it. It keeps most of the value of being connected and removes the most dangerous part. It works only if the separation is real, though, and it leaves some smaller risks.

## Why it works

The damage in these attacks came from attackers changing settings. They pushed setpoints to 110°C and 150°C and muted alarms. If the controls can't be reached from the internet, that kind of attack simply isn't possible remotely, however good the attacker's tools or AI are.

Meanwhile the operator keeps nearly everything that made connecting worthwhile:

- alarms sent to phones at 2 a.m.,

- the temperature logs regulators require,

- trend data technicians can use to diagnose faults,

- energy reporting.

What you give up is remote adjustment, which is the feature people need least and attackers want most.

## The catch: the separation has to be real

Many systems that look separated aren't.

- **Same box, different features.** If monitoring and control run on the same controller, an attacker who breaks into the monitoring side can often switch to the control side. The flaw in these attacks was a flaw in the controller's login check, so anything that exposes that same device to the internet is still exposing the controls.

- **A "read-only" setting in software.** If a setting or a login role is all that makes it read-only, it can be bypassed by a bug or changed by mistake.

- **Shared network.** If the monitoring gateway sits on the same network as the controllers, a compromised gateway becomes a stepping stone.

Real separation means one of these:

- **A separate sensor.** An independent temperature sensor with its own connection, physically unable to send commands to the refrigeration controller.

- **A one-way link.** The controller pushes data out through a unidirectional gateway, sometimes called a data diode, that physically can't carry traffic back in. Full industrial versions are expensive, but simple one-way setups are affordable for smaller sites.

## The risks that remain

Taking the controls offline changes what an attacker can do. They can no longer destroy stock, but they can still try to mislead.

1.  **False readings.** An attacker who controls the monitoring feed could hide a real failure by showing normal temperatures while a compressor dies. Or they could fake an emergency so staff throw out good stock. Either way, the attack shifts from damaging equipment to manipulating people.

2.  **Silenced alerts.** Blocking or flooding alerts means a real breakdown goes unnoticed. This one matters because the alarms were deliberately muted in these attacks.

3.  **Using the monitoring device for other purposes.** An internet-connected monitoring box can still be recruited for other attacks. Investigators found compromised controllers being used to send spam and route proxy traffic: IP addresses that sent outgoing email while receiving none. That doesn't hurt the store directly, but it adds to the wider problem.

4.  **Data exposure.** Temperature and energy data can reveal business information, such as opening hours and stock levels. That's a minor risk compared with the others.

## Simple fixes for those risks

- **Keep a local alarm that doesn't depend on the internet:** a buzzer or a standalone thermometer in the store. If the connected readings and the local alarm disagree, staff know something is wrong.

- **Cross-check before acting.** No stock gets thrown out on the strength of a remote alert alone; someone checks the local reading first.

- **Harden the monitoring device.** Strong passwords, regular updates and outbound-only traffic, so it's a poor target for recruitment.

## The economics

This is probably the best trade-off available. The cost is low: a separate sensor or a one-way gateway is cheap compared with one night of spoiled stock. The benefit is large: the attacks that scale and destroy goods are gone, and only smaller risks of deception remain.

It also changes the attacker's payoff. Destroying the stock of hundreds of stores in one night is a dramatic, political result. Feeding false readings to individual stores is slower, more local and less dramatic, so it's much less attractive to hacktivists who want headlines.

In the policy package, this would refine the "not reachable by default" part: **monitoring may be connected, controls may not, and the two must be physically separated, with an independent local alarm as the backup.**
