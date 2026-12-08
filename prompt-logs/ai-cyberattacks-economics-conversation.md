# AI, Cyberattacks and Economics: Conversation Transcript

*Topic: How the rise in AI-enabled cyberattacks, focused on the 2026 refrigeration attacks, relates to micro and macroeconomics.*

---

## 1. Prompt

> how does the increase in cyber attacks due to the prevalance of AI relate to micro (elasticity, market structure, incentives, who captures what) and macro (growth, fiscal and monetary policy, trade) especially focus on the recent cyber attacks on refrigerators worldwide

## Response

The refrigerator attacks are real, but I haven't found any reporting that ties them to AI. So the clearest economic reading is that AI makes attacks cheaper, and these incidents show where the cost of insecurity ends up. Here's how that works at the micro and macro level.

### What actually happened

- **Wave 1, 11–12 October 2026:** hundreds of supermarkets in one country were hit, about 700 according to that country's government. That country was France.
- **Wave 2, 1–2 November:** at least six more countries were hit, with reports from several others in the days after. This time small shops and butchers were caught as well as chains.
- **How it was done:** Investigators believe the attackers most likely got in through CVE-2026-25085, a flaw in the controller's login check that lets an unauthenticated user past the password prompt. In one documented case, two admin sessions read the settings of 31 devices and then made 743 changes, including setpoints of 110°C and 150°C.
- **Who was hit beyond grocers:** French blood labs, US military bases, and grocery chains across 11 nations.
- **Who did it:** Nobody has been shown to be behind either wave. When two self-styled hacktivist groups claimed them in early November, investigators said the claim could not be verified.
- **The key detail for economics:** The controller maker said most units hit were models it no longer updated, or newer ones never given the update.

### Microeconomics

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

### Macroeconomics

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

### The bottom line

The fridge attacks used no new methods and old, unpatched devices. AI's role is in the general trend, not these specific incidents. It drives the cost of attacking toward zero, while security costs and losses keep landing on device owners and the public rather than on the companies that make the devices. That gap between who sets security levels and who pays for failures is the core micro story. The macro story is the response: a growing security tax, new regulation and fragmenting trade.

Sources:
- [Help Net Security: Hackers abuse refrigeration controllers](https://www.helpnetsecurity.com/?p=390739)
- [Sagnik Bhattacharya: Secure refrigerator from being hacked](https://sagnikbhattacharya.com/blog/secure-refrigerator-from-being-hacked)
- [TechBytes: The fridge hacking spree](https://techbytes.app/posts/the-fridge-hacking-spree-is-an-internet-of-things-wake/)
- [Silicon Report: US agencies warn hackers are targeting refrigeration systems](https://www.siliconreport.com/us-agencies-warn-hackers-are-targeting-refrigeration-systems)
- [Notizie.it: Protect your connected fridge](https://www.notizie.it/en/5-essential-measures-to-protect-your-connected-fridge/)

---

## 2. Prompt

> Identify and explain the challenge: what it is, who it affects, and why it is a problem now rather than in general

## Response

The challenge is that it's getting cheaper and easier to attack internet-connected equipment that keeps physical goods safe. Meanwhile the incentives to secure that equipment are weak and point the wrong way. The refrigerator attacks are the clearest recent example.

### What the challenge is

It's a mismatch between who decides how secure a device is and who pays when it fails.

- **Makers decide.** Equipment makers set the security level and decide how long to keep sending updates.
- **Others pay.** Store owners, shoppers, patients, insurers and governments absorb the losses.
- **The fridge attacks show the gap.** The controller maker said most of the units hit were models it no longer updated, or newer models that never got the fix. The attackers used no new technique. They walked through a known flaw: a flaw in the controller's login check that lets an unauthenticated user past the password prompt.

So the problem isn't really a technology failure. It's an incentive failure: security is under-supplied because the people who could fix it don't bear the cost of leaving it broken.

### Who it affects

- **Small retailers and butchers.** They're hit hardest because they have no security staff and thin margins. In the second wave, small shops and butchers were caught as well as chains. One Belgian butchery owner found that refrigerator temperatures had climbed as high as 18°C.
- **Health systems.** The same kind of attack reached French blood labs, US military bases, and grocery chains across 11 nations. Here the loss is safety, not just money.
- **Consumers.** They pay through thrown-out food, shortages and higher prices once insurance and security costs are passed on.
- **Insurers.** One flaw hitting thousands of sites at once means correlated losses, which are much harder to price and absorb.
- **Governments.** They carry the costs of incident response, regulation and defense, especially when attacks look politically motivated.
- **Device makers.** In the short run they gain from selling replacements, but they face reputational damage and new legal liability.

### Why it's a problem now

None of this is new in principle. Hackers recruited a refrigerator into a spam botnet back in 2013–14. What has changed is several things at once.

1. **Attacks now destroy physical goods instead of borrowing computing power.** In 2014 the fridge was just one of many devices sending spam, and the owner barely noticed. In 2026 attackers set controllers to setpoints of 110°C and 150°C, wiping out stock and threatening medical supplies.
2. **Attacks now run at scale across borders.** France's first wave hit about 700 supermarkets. The second spread to at least a dozen countries within weeks, because many companies rely on the same few vendors' equipment.
3. **The cost of attacking is falling.** AI tools make it cheaper to scan for exposed devices, find known flaws and run attacks at scale. I haven't seen evidence that AI was used in these particular attacks, so this point is about the general trend, not this incident. Even so, it means more groups can afford to attack low-value targets like fridges, just to cause disruption.
4. **There's a backlog of old, unpatched equipment.** Years of connected devices are still in service after their makers stopped updating them. Before the second wave, more than "1,700 instances of the affected Danfoss software were exposed to the internet."
5. **Geopolitics gives attackers a reason.** Pro-Russian groups claimed the supermarket attacks on November 4, though investigators couldn't verify the claim. Food systems are now seen as a target for political pressure, not just a place to make money.
6. **Regulators are acting right now.** Europe's Cyber Resilience Act came into force on September 11, 2026, and US agencies issued warnings on Nov. 5. How the rules shift the cost of security onto makers is being decided in the next year or two, so this is when the economic analysis matters most.

### In one sentence

The cost of attacking connected equipment is falling. That equipment now controls food and medicine, and the companies that set its security don't pay for its failures. The fridge attacks show the cost of that gap is now physical, cross-border and immediate, at the moment governments are deciding who should pay for it.

Sources:
- [Help Net Security: Hackers abuse refrigeration controllers](https://www.helpnetsecurity.com/?p=390739)
- [Sagnik Bhattacharya: Secure refrigerator from being hacked](https://sagnikbhattacharya.com/blog/secure-refrigerator-from-being-hacked)
- [TechBytes: The fridge hacking spree](https://techbytes.app/posts/the-fridge-hacking-spree-is-an-internet-of-things-wake/)
- [Cybernews: Who's behind the wave of refrigerator hacks](https://cybernews.com/security/europe-supermarket-refrigerator-hacks/)
- [Privacy Guides: European supermarkets face another wave](https://www.privacyguides.org/news/2026/11/04/european-supermarkets-face-another-wave-of-refrigerator-cyberattacks.md)
- [Notizie.it: Protect your connected fridge](https://www.notizie.it/en/5-essential-measures-to-protect-your-connected-fridge/)

---

## 3. Prompt

> Analyze implications: what the mechanism is doing now, and what it does next under conditions you name

## Response

The mechanism has four parts that reinforce each other:

1. **Attacks are getting cheaper.** Scanning for weak devices and attacking them is cheap, and AI tools are pushing the cost down further. I haven't found evidence that AI was used in the fridge attacks themselves.
2. **There's a large stock of old, exposed equipment.** Many controllers are still running years after their makers stopped updating them.
3. **A few vendors supply most of the market.** So one flaw becomes a weakness across a whole sector.
4. **Losses fall on someone else.** The makers set the security level; store owners, consumers, insurers and governments absorb the losses.

The result is that cheap attacks cause large, simultaneous physical losses for people who had no say in how secure the equipment was.

### What it's doing now

**1. Shifting costs downstream.** Each wave pushes losses onto store operators. The second wave hit small shops and butchers as well as chains, firms with no security staff and thin margins. Their losses aren't priced into the controllers they bought.

**2. Turning a hidden risk into one people can see.** Before October, cold-chain cyber risk was easy to ignore. Since then it's visible, and the market is reacting:
- demand for security services and patching jumps,
- insurers start repricing or excluding cyber-physical losses,
- some operators disconnect their equipment or add manual overrides. Going back to "dumb" equipment is a rational response.

**3. Pulling in governments.** US agencies warned on Nov. 5, 2026, that hackers are targeting unpatched and internet-accessible commercial refrigeration systems. Europe's Cyber Resilience Act took effect in September and requires companies to report exploited vulnerabilities within 24 hours. The cost is starting to move back toward makers, but only partly and slowly.

**4. Favoring larger firms.** Big chains can afford security teams and stockpiles; small operators can't. Each wave quietly pushes the industry toward consolidation.

**5. Raising the political payoff.** Hacktivist groups claimed the attacks, though the claim hasn't been verified. Either way, the attacks showed that food systems can be used for coercion, and that invites copycats.

### What it does next, under five named conditions

#### A. Nothing changes: no liability shift, slow patching
- Attacks repeat in waves and spread to similar systems such as HVAC, pharmacy storage and water treatment controls.
- Insurers write cyber-physical losses out of standard policies, so operators carry the risk themselves.
- Small retailers face recurring losses, and some exit or sell.
- The economy pays a permanent security tax: money spent protecting existing output instead of growing it.
- Uptake of connected equipment slows, and some of its productivity gains are lost.

#### B. Makers become liable, through EU enforcement and similar US or UK rules
- Makers now bear the cost of insecurity, so they patch longer, ship safer defaults and sell security as part of the product.
- Device prices rise and cheap connected equipment gets scarcer.
- Large vendors that can afford compliance gain market share, which raises concentration but lowers risk.
- There's a vulnerable transition period. Rules cover new products, but the old installed base stays exposed for years unless retrofits are required or subsidized.
- Net effect: lower losses over time, at the price of higher equipment costs and less competition.

#### C. AI-driven offense outpaces defense
- The cost of attacking keeps falling faster than the cost of defending, so small, unprofitable targets become worth hitting purely for disruption.
- Attacks happen more often and hit many sites at once. That's what breaks insurance markets: losses stop being independent and become catastrophic.
- Pressure builds for a government backstop, modeled on terrorism reinsurance schemes.
- Macro effect: recurring supply shocks in food and medicine. Inflation becomes more volatile, and central banks can no longer treat these shocks as one-offs.

#### D. AI-driven defense catches up, through automated scanning, patching and anomaly detection
- The cost of defending falls too. Attacks don't disappear, but fewer of them succeed.
- The advantage goes to whoever can deploy AI defense. That's large firms and vendors, unless security is bundled as a cheap managed service for small operators.
- If it isn't bundled, the gap between big and small firms widens even while total losses fall.
- This is the best case, but it depends on defense reaching the old installed base, not just new equipment.

#### E. Geopolitical escalation: confirmed state backing or wider hybrid warfare
- Cold-chain attacks become a tool of pressure between states.
- Trade restrictions follow: trusted-vendor lists, certification requirements and origin rules for connected equipment. These work as barriers that fragment the market.
- Defense budgets take on cyber resilience for civilian systems.
- Supply chains for connected equipment split along political lines. That raises costs but reduces single points of failure.

### What decides which path we're on

| Signal to watch | Points toward |
|---|---|
| Insurers excluding cyber-physical losses | A or C |
| Enforcement actions or lawsuits against controller makers | B |
| Attacks spreading beyond refrigeration, e.g. to HVAC or water | A or C |
| Mandated retrofits or subsidies for old equipment | B, faster |
| Managed security services priced for small firms | D, more evenly shared |
| Governments attributing the attacks to a state | E |

### The core implication

Right now the mechanism moves money from small operators and consumers to security vendors and equipment replacement, while the makers who set security levels pay little. What happens next depends mainly on two things:
- **Liability:** whether the cost moves back to makers (path B).
- **The AI race:** whether attacking or defending gets cheaper faster (path C versus path D).

If neither changes, path A becomes the default: repeated waves, a growing security tax, and consolidation driven less by efficiency than by who can afford to survive attacks.

---

## 4. Prompt

> Propose policy or strategy, and defend it against the obvious objection

## Response

I'd make makers pay for the insecurity they create, and cap how much damage any successful attack can do. Preventing every breach is impossible, but limiting the harm is cheap.

### The proposal: secure-by-default plus a duty to fail safe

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

### The obvious objection

*"This raises costs, kills innovation and entrenches big incumbents. Small vendors can't absorb liability, equipment gets pricier, and the small retailers you want to protect end up paying more. Let the market sort it out."*

#### The reply

**The costs already exist; the policy moves them.** Today they show up as spoiled stock, destroyed blood supplies and rising premiums, paid by people who had no say. Making makers pay doesn't create new costs. It puts them where they can be reduced most cheaply, because a maker can patch a flaw once for thousands of sites, while every butcher would otherwise have to defend separately.

**The market has already had its chance.** Buyers can't judge security when they buy, and the losses fall on third parties, so the market under-supplies it. The evidence is the attacks themselves: the controller maker said most units hit were models it no longer updated, or newer ones never given the update. A market that worked would not have left that much exposed equipment running.

**The liability is limited.** It isn't strict liability for every breach. It covers only known, unpatched flaws during a period the maker chose and printed on the label. Makers that follow a recognized standard get a safe harbor. A maker that wants less risk can offer a shorter period, and buyers can see that and price it in.

**The most effective part is cheap.** Hardware limits on setpoints and protected alarms are basic engineering, not costly research. They remove most of the potential damage at little added cost to the product.

**It works against incumbents, not for them.**
- Publishing firmware at end of support creates a market for third-party maintenance and lets new firms compete on support, not just hardware.
- A common standard with a safe harbor gives small vendors a clear, fixed set of requirements instead of open-ended legal risk. Uncertainty hurts small firms more than rules do.
- Right now small retailers are the ones being pushed out by repeated losses. Doing nothing leads to consolidation too, just through attrition.

**It doesn't add much burden in Europe.** The Cyber Resilience Act already requires companies to report exploited vulnerabilities within 24 hours. This proposal builds on that rather than adding a second set of rules.

#### Two secondary objections

- **"Just go after the attackers."** Attribution is slow and the claimed groups may be state-linked and out of reach. The groups claimed the attacks, but investigators couldn't verify the claim. A policy that depends on catching attackers fails exactly where it matters. Pursuing attackers should continue, but it can't be the main line of defense.
- **"Mandatory fail-safes stop innovation in remote features."** They only cover critical safety ranges. Remote monitoring, efficiency tuning and AI optimization all stay allowed; they just can't move the equipment outside safe limits.

### Why this works under the scenarios from the last answer

- **If AI makes attacking cheaper faster than defending (scenario C):** hardware fail-safes still cap the damage, so cheaper attacks matter much less.
- **If defense catches up (scenario D):** the managed-service requirement spreads the benefit to small firms instead of only large ones.
- **If geopolitics escalates (scenario E):** open firmware and common standards reduce dependence on any single vendor without banning foreign equipment outright.

The policy holds up under any of these outcomes, which is the main reason to choose it over narrower fixes like liability alone or government subsidies alone.

---

## 5. Prompt

> might one way to mitigate this be to take machines off the internet if they don't need to be connected?

## Response

Yes. Taking machines off the internet when they don't need to be on it is probably the single cheapest and most effective step available. It also fits the policy from the last answer well. The catch is that "don't need to be connected" is less clear-cut than it sounds.

### Why it works so well

These attacks depended on reachability. Investigators tied them to controllers exposed to the internet, and before the second wave, more than "1,700 instances of the affected Danfoss software were exposed to the internet." Attackers scanned for those devices and logged straight in through a known flaw.

Taking a machine offline cuts out that whole route. It also changes the economics:

- **Attacks stop scaling.** One person, or one AI tool, can scan the whole internet in hours. Reaching an offline machine means physical access or getting inside a specific store's network, which is slow, costly and local.
- **AI loses most of its edge.** Cheap automated attacks rely on finding targets automatically. Offline machines are invisible to scanning.
- **Correlated losses become separate incidents.** One flaw can no longer hit 700 stores in one night. That's the difference between an insurable risk and a catastrophic one.

### Why it isn't simply done already

Connectivity does provide real value, which is why operators connected these machines in the first place:

- **Alarms:** a store owner gets a text at 2 a.m. when a freezer warms up. Ironically, that's exactly what the attackers muted.
- **Food-safety records:** many regulators require continuous temperature logs.
- **Remote servicing:** technicians can diagnose problems without driving out.
- **Energy savings:** remote tuning cuts electricity bills.

So a full disconnect swaps one risk for another: you're safe from attackers, but slower to notice a genuine breakdown. For a blood bank, missing a real failure could be as bad as an attack.

There's also an incentive problem. Each operator connects for its own convenience, while the risk of being part of a mass attack is shared. The private benefit of connecting is higher than the social benefit, so the market leaves too many machines exposed.

### The practical middle ground

The real goal is "not reachable from the internet" rather than "offline". Most of the benefits survive:

- **One-way, outbound-only monitoring.** The controller sends temperature data and alarms out, but accepts no incoming commands. You keep alerts and logs while giving attackers nothing to control.
- **Local control only.** Setpoint changes require someone physically on site, or a confirmation on site.
- **Secure remote access when it's truly needed.** Technicians connect through a VPN or a vendor gateway that requires strong logins, never via a controller sitting openly on the internet.
- **Network separation.** Refrigeration runs on its own network, separate from guest Wi-Fi and point-of-sale systems.

### The limits

- **Offline isn't invulnerable.** A technician's infected laptop or a USB stick can still get in. But those attacks don't scale, which is the point.
- **It doesn't fix the backlog by itself.** Someone still has to find and reconfigure thousands of exposed devices, which is why the retrofit program and national scanning from the proposal still matter.
- **Settings drift back over time.** A technician may reconnect a machine for convenience and forget about it. That's why it works better as the manufacturer's default than as advice to each operator.

### How it fits the policy

I'd add it as a sixth part of the package: **not reachable by default.** Critical controllers would ship unable to accept remote commands from the internet, with remote access as a deliberate, secured opt-in. That moves the decision from thousands of busy store owners to a handful of makers, the same logic as the rest of the proposal.

Combined with hardware fail-safes, you get two layers. Most machines can't be reached at all, and any that are reached can't be pushed into dangerous settings.

---

## 6. Prompt

> what if the monitoring systems are still connected to the internet but the actual controls to the mchines in question are not?

## Response

That's a strong design, and it's close to what security engineers recommend for industrial systems: let the internet read from the machine but never write to it. It keeps most of the value of being connected and removes the most dangerous part. It works only if the separation is real, though, and it leaves some smaller risks.

### Why it works

The damage in these attacks came from attackers changing settings. They pushed setpoints to 110°C and 150°C and muted alarms. If the controls can't be reached from the internet, that kind of attack simply isn't possible remotely, however good the attacker's tools or AI are.

Meanwhile the operator keeps nearly everything that made connecting worthwhile:
- alarms sent to phones at 2 a.m.,
- the temperature logs regulators require,
- trend data technicians can use to diagnose faults,
- energy reporting.

What you give up is remote adjustment, which is the feature people need least and attackers want most.

### The catch: the separation has to be real

Many systems that look separated aren't.

- **Same box, different features.** If monitoring and control run on the same controller, an attacker who breaks into the monitoring side can often switch to the control side. The flaw in these attacks was a flaw in the controller's login check, so anything that exposes that same device to the internet is still exposing the controls.
- **A "read-only" setting in software.** If a setting or a login role is all that makes it read-only, it can be bypassed by a bug or changed by mistake.
- **Shared network.** If the monitoring gateway sits on the same network as the controllers, a compromised gateway becomes a stepping stone.

Real separation means one of these:
- **A separate sensor.** An independent temperature sensor with its own connection, physically unable to send commands to the refrigeration controller.
- **A one-way link.** The controller pushes data out through a unidirectional gateway, sometimes called a data diode, that physically can't carry traffic back in. Full industrial versions are expensive, but simple one-way setups are affordable for smaller sites.

### The risks that remain

Taking the controls offline changes what an attacker can do. They can no longer destroy stock, but they can still try to mislead.

1. **False readings.** An attacker who controls the monitoring feed could hide a real failure by showing normal temperatures while a compressor dies. Or they could fake an emergency so staff throw out good stock. Either way, the attack shifts from damaging equipment to manipulating people.
2. **Silenced alerts.** Blocking or flooding alerts means a real breakdown goes unnoticed. This one matters because the alarms were deliberately muted in these attacks.
3. **Using the monitoring device for other purposes.** An internet-connected monitoring box can still be recruited for other attacks. Investigators found compromised controllers being used to send spam and route proxy traffic: IP addresses that sent outgoing email while receiving none. That doesn't hurt the store directly, but it adds to the wider problem.
4. **Data exposure.** Temperature and energy data can reveal business information, such as opening hours and stock levels. That's a minor risk compared with the others.

### Simple fixes for those risks

- **Keep a local alarm that doesn't depend on the internet:** a buzzer or a standalone thermometer in the store. If the connected readings and the local alarm disagree, staff know something is wrong.
- **Cross-check before acting.** No stock gets thrown out on the strength of a remote alert alone; someone checks the local reading first.
- **Harden the monitoring device.** Strong passwords, regular updates and outbound-only traffic, so it's a poor target for recruitment.

### The economics

This is probably the best trade-off available. The cost is low: a separate sensor or a one-way gateway is cheap compared with one night of spoiled stock. The benefit is large: the attacks that scale and destroy goods are gone, and only smaller risks of deception remain.

It also changes the attacker's payoff. Destroying the stock of hundreds of stores in one night is a dramatic, political result. Feeding false readings to individual stores is slower, more local and less dramatic, so it's much less attractive to hacktivists who want headlines.

In the policy package, this would refine the "not reachable by default" part: **monitoring may be connected, controls may not, and the two must be physically separated, with an independent local alarm as the backup.**

---

## 7. Prompt

> "It is elastic." Elasticity of what, with respect to what? If AI lowers the cost of an attack, is that a movement along a curve or a shift of one, and which curve?

## Response

Fair challenge. My earlier phrase, "AI is making the supply of attacks more elastic," mixed up two separate claims. A lower cost is a **shift** of a curve. Elasticity is about the **shape** of a curve. Here's the precise version.

### Set up the "market" for attacks

There's no ordinary market, so treat it as an attacker choosing how many attacks to carry out:

- **Marginal cost curve (MC), the supply side.** The cost of each extra attack: finding a target, getting in, running the attack, plus the risk of being caught. It slopes upward because the easy targets get used first.
- **Marginal benefit curve (MB), the payoff side.** The expected payoff of each extra attack: political attention, disruption, ransom, times the chance it succeeds. It slopes downward because the best targets are hit first and each extra one adds less.

Attacks happen up to the point where MB = MC.

### AI lowering the cost: a shift, and which curve

AI lowering the cost of an attack **shifts the MC curve down and to the right**. At every quantity, each attack costs less. Nothing about the payoff of an attack has changed, so MB doesn't move.

The result is a **movement along the MB curve** to a new equilibrium with more attacks, each with a lower marginal payoff. Attackers now go after targets that used to be not worth the effort, like a butcher's freezer.

The defensive steps from earlier hit the **other** curve:
- **Fail-safe limits** lower the damage any one attack can do, which shifts MB down.
- **Separating monitoring from control** turns destructive attacks into deceptive ones, which shifts MB down again.

### So where does elasticity come in?

The precise question is: **how much does the number of attacks rise when the cost per attack falls?** That's the elasticity of attack quantity with respect to cost, and it depends on how steep the **MB curve** is, not the MC curve.

- **Steep MB curve (inelastic):** few targets are worth attacking at any cost, so a big cost drop adds only a few attacks.
- **Flat MB curve (elastic):** many targets have a similar payoff, so a small cost drop brings a flood of new attacks.

The fridge attacks look like the elastic case. Thousands of exposed controllers each offered about the same payoff, a night of spoiled stock and a headline. When the cost per target fell, quantity jumped, from about 700 stores in one country to a dozen countries a few weeks later.

### The legitimate version of the elasticity claim

There is a defensible sense in which AI changes the **shape** of the supply curve, not just its position.

Automated scanning and exploitation make the cost of each extra target almost zero and almost constant. MC goes from sloping upward to nearly **flat**, which means supply is close to perfectly elastic at a low cost. Then it hits a wall: **you can't attack a device you can't reach**. So the supply curve becomes:

- **flat** at a near-zero cost, up to the number of reachable devices,
- **vertical** at that number.

This has two implications:

1. Once the cost of attacking is near zero, further AI improvements barely matter. The number of attacks is set by the payoff and the stock of reachable targets.
2. Taking controls off the internet is effective because it **shifts the vertical part of the curve to the left**. It shrinks the set of targets that can be attacked at all. That's a different lever from making attacks more expensive, and it works even when attacking is nearly free.

### Corrected statement

"AI shifts the marginal cost of attacks down, which moves attackers along a fairly elastic payoff curve toward many more low-value targets. Automation also flattens the cost curve, so the binding limit becomes the number of reachable devices, which is exactly what taking controls offline reduces."

One related tidy-up: the post-attack jump in demand for security was also a **shift** of the demand curve, driven by higher perceived risk, not a movement along it, because the price of security services didn't change first. And when I said demand for chilled food is price-inelastic, that was a proper elasticity statement: quantity responds weakly to the food's own price.

---

## 8. Prompt

> Who pays? When a connected refrigerator is hacked, who bears the cost: the maker, the owner, or someone else? If the maker does not pay for the damage, what does that tell you about how much security makers choose to build in, and does it point to a policy other than taking devices offline?

## Response

Mostly the owner pays, along with insurers, customers and third parties. The maker pays very little. That means makers build in less security than society would want, and the fix that follows is to make makers pay for insecurity. Taking devices offline is something owners do to protect themselves; making makers pay goes after the root cause.

### Who pays

When a store's refrigeration is hacked, the cost spreads out like this:

- **The owner pays first and most:** spoiled stock, cleanup, emergency technicians, lost sales, staff time. A small butcher absorbs all of it.
- **Insurers pay if the owner has cover,** then pass it on to everyone through higher premiums or exclusions.
- **Customers pay** through higher prices and empty shelves.
- **Third parties pay without being involved at all.** Patients rely on blood-lab supplies. Strangers receive spam and proxy traffic from hijacked controllers. Governments pay for incident response.
- **The maker pays little:** some lost reputation, maybe some lost sales, and in practice little or nothing for the damage.

There are legal reasons the maker escapes. Contracts often limit liability, and courts usually make it hard to recover purely financial losses. Europe's new product liability law changes this, but with two big gaps for this case:

1. **It covers only new products.** It applies to products placed on the EU market or put into service after 9 December 2026. The controllers already hacked were sold before that.
2. **It excludes business property.** Covered damage is property damage excluding the defective product itself and property used exclusively for professional purposes. A supermarket's freezer stock is business property, so supermarkets are mostly outside the new protection.

The law does move in the right direction for consumers. A product may also be treated as defective because of a failure to provide software updates or security updates necessary to address cybersecurity vulnerabilities, and companies cannot contractually exclude or limit their liability for software or cybersecurity defects. But the businesses hit in these attacks still bear their own losses.

I'm not a lawyer, and national rules vary, so treat this as a general picture rather than advice on any specific claim.

### What that tells you about how much security makers build in

A maker adds security up to the point where its own extra cost equals its own extra benefit. Three things keep that benefit low:

1. **It leaves out damage to others.** Spoiled stock, sick patients and spam victims don't show up on the maker's balance sheet, so its benefit curve sits well below society's. The gap between the two is the external damage.
2. **Buyers can't see security.** Store owners can't judge a controller's security when they buy it, so they won't pay more for it. Even the sales benefit to the maker is small.
3. **Old models stop paying.** Once a model is no longer sold, updates are pure cost. Worse, a hacked old controller may lead to a sale of a new one. Unsurprisingly, the controller maker said most units hit were models it no longer updated.

So the maker stops where its own benefit runs out, well short of where society's benefit would justify. Underinvestment isn't a failure of competence. It's the rational response to the incentives.

### The policy that follows: make the maker pay

If the problem is that makers don't bear the cost of insecurity, the direct fix is to put it back on them. There are four tools:

- **Liability:** makers pay for damage caused by flaws they knew about and didn't fix.
- **Required standards upfront:** minimum security rules, like the Cyber Resilience Act, before a product can be sold.
- **Disclosure:** security labels and guaranteed update periods, so buyers can compare products and pay for security.
- **Insurers recovering from makers:** an insurer that pays the store then claims against the maker, so the cost ends up with the maker without each shop having to sue.

Liability alone is weak here. Each loss is small, damage is spread across many victims, and attacks are hard to trace and prove. Suing is costly, so few victims would bother. That argues for **standards plus liability with group claims,** with insurers doing much of the recovery.

Two gaps from the European law would need closing:
- **Extend coverage to business property,** at least for critical uses like food and medicine cold chains and for small businesses. That's exactly where the losses fell.
- **Deal with the existing installed base,** for example with a duty to patch or switch to a safe mode for devices already sold, funded by a levy on makers. Otherwise the new rules protect only future buyers.

### How this relates to taking devices offline

The two are complements, but they answer different questions.

- **Offline** is a precaution taken by owners. It shrinks the set of devices attackers can reach, which works even if attacking is nearly free.
- **Liability** fixes why devices were exposed in the first place. If makers don't pay, they have no reason to ship devices offline by default, with physical safety limits, or with long update periods. Every store owner has to do the work themselves, and many won't.

The useful principle is to put the burden on whoever can prevent the loss most cheaply. For software flaws, that's clearly the maker, who can patch once for thousands of sites. For network setup, owners can disconnect, but makers can do it more cheaply and reliably by making disconnection the default.

Once makers pay for damage, they'll choose "monitoring connected, controls offline" on their own, because it's the cheapest way to cut their own risk. Taking devices offline becomes something liability produces, not a separate policy owners have to remember to follow.

Sources:
- [Reed Smith: The new EU Product Liability Directive](https://www.reedsmith.com/articles/the-new-eu-product-liability-key-implications-autonomous-vehicle/)
- [American Bar Association: Europe rewrites the product liability playbook](https://www.americanbar.org/groups/litigation/resources/newsletters/mass-torts/europe-rewrites-product-liability-playbook-global-manufacturers-directive-2024-2853/)
- [Reed Smith: PLD, software and cybersecurity](https://www.reedsmith.com/articles/eu-product-liability-directive-software-digital-products-cybersecurity/)
- [Sagnik Bhattacharya: Secure refrigerator from being hacked](https://sagnikbhattacharya.com/blog/secure-refrigerator-from-being-hacked)

---

## 9. Prompt

> regarding "One related tidy-up: the post-attack jump in demand for security was also a shift of the demand curve, driven by higher perceived risk, not a movement along it, because the price of security services didn't change first. And when I said demand for chilled food is price-inelastic, that was a proper elasticity statement: quantity responds weakly to the food's own price."
>
> Has the demand for security gone up? I feel like the US at least isn't taking cyber security threats as seriously as they even have in the past.

## Response

You're partly right. It depends on whose demand you mean.

- **The US federal government** has cut its own cybersecurity capacity.
- **Private organizations** worldwide are spending more on security.
- **Cold-chain operators** responded to these attacks slowly and unevenly.

So my line about a "post-attack jump in demand" was too confident. Here's the corrected picture.

### US federal government: less capacity

- **Staffing has fallen sharply.** About 1,000 employees left CISA, the main civilian cyber agency, leaving it with about two-thirds of its former 3,200 staff. Its field advisers, who help organizations get federal help, fell from 164 to about 97.
- **The 2026 budget proposal cut further.** It sought to cut $495 million from CISA and nearly 30% of its workforce (1,083 positions).
- **The 2027 proposal goes further still.** Released in April 2026, it would cut another $707 million from CISA.
- **The administration's rationale:** the White House says the cuts refocus CISA on defending federal networks and critical infrastructure. Critics question whose definition of "core mission" that is, and object especially to the end of election-security funding.

The agencies haven't stopped working. US federal agencies issued a joint alert on November 5, 2026, after the European attacks. But warnings are cheap; the follow-up work of helping operators find and fix exposed devices is the kind of capacity that has shrunk.

In curve terms, the government's own demand for cybersecurity has **shifted left**. That's a policy choice, not a response to a change in the price of security.

### Private sector: still rising, at least in total

Gartner's latest forecast is 12.7% growth at constant currency for 2026, and it has raised its forecast through the year. One summary of its September update puts worldwide spending at $247.5 billion in 2026.

Rising spending is consistent with higher demand, but it isn't proof. Spending is price times quantity, so a tight labor market for security staff can raise spending without any more security being bought.

### The fridge attacks specifically: slow and uneven

- **Europe was slow after the first wave.** After the October attack in France, France's cyber agency advised disconnecting refrigeration controllers with public IP addresses from the internet. Three weeks later, retailers in other countries were hit by nearly identical attacks. Analysts said the slow response was understandable given how complex the systems are and how many vendors typically manage them.
- **The UK has moved since.** UK supermarkets disconnected thousands of refrigeration controllers, and the controller maker RDM deployed security patches.
- **Insurers expect demand for new cover.** One insurance specialist said insurers should expect demand to grow for coverage of cyber-triggered physical damage. That's still a forecast, not something measured.

So the attacks did shift demand to the right in some places. The shift was delayed, concentrated among large firms and some countries, and in the US is mostly visible as warnings rather than spending.

### Why public and private demand diverge

This links to the "who pays" question.

**Government cyber defense is largely a public good.** Free information-sharing, warnings to operators, and national scanning for exposed devices protect everyone, including firms that pay nothing toward them. Markets underprovide public goods because each firm hopes to benefit from what others pay for.

When the government provides less of it, three things follow:
- **Large firms partly replace it** by buying private threat intelligence and managed security. That's part of why private spending keeps rising, and it means some of that growth is replacement, not extra protection.
- **Small firms mostly can't.** Field advisers who help small organizations were among the cuts, which hits exactly the butchers and small grocers that bore the losses here.
- **The total can fall even when private spending rises.** If private spending replaces public provision less than one-for-one, and it usually does for public goods, society ends up with less security overall.

### Corrected statement

"Demand for security shifted to the right among large private firms and in some countries after the attacks. US federal demand shifted to the left by policy choice. Higher private spending only partly replaces what was cut, and it leaves small operators most exposed."

That also strengthens the case from the last answer. If government isn't going to provide the protection directly, making makers pay for insecurity becomes a more important way to get it, because it doesn't depend on public budgets.

Sources:
- [TechTarget: CISA and partners face budget overhauls, cuts](https://www.techtarget.com/news/News-brief-CISA-and-partners-face-budget-overhauls-cuts/836560/)
- [The Next Web: Trump's FY27 budget would cut $700M from CISA](https://thenextweb.com/news/cisa-budget-cut-700-million-trump-fy27)
- [Infosecurity Magazine: Trump budget plan to cut nearly 1,000 jobs at CISA](https://www.infosecurity-magazine.com/news/trump-cut-nearly-1000-jobs-cisa/)
- [Gartner: Sector Overview, Information Security and Risk Management, 3Q26](https://www.gartner.com/en/documents/8628733)
- [Software Strategies Blog: Gartner information security forecast](https://softwarestrategiesblog.com/tag/gartner-information-security-forecast/)
- [CSO Online: European supermarkets that failed to act](https://www.csoonline.com/article/4243371/european-supermarkets-that-failed-to-act-after-french-freezer-attack-are-now-feeling-the-heat.html)
- [Network World: Same story, CERT-FR advice](https://www.networkworld.com/article/4243515/european-supermarkets-that-failed-to-act-after-french-freezer-attack-are-now-feeling-the-heat-2.html)
- [Beinsure: UK supermarkets disconnect thousands of controllers](https://beinsure.com/news/uk-supermarket-refrigeration-cyber-security-operation-prevents-mass-attacks/)
- [Insurance Times: Demand for cyber-triggered physical damage cover](https://www.insurancetimes.co.uk/news/fridge-cyber-attack-turns-up-heat-on-demand-for-cyber-triggered-physical-damage-cover/1460176.article)
- [Nation Thailand: US urges stronger cyber defences for industrial refrigeration](https://www.nationthailand.com/news/world/40073187)

---

## 10. Prompt

> The policy. Which systems must come off the internet, who decides, and who enforces it? You name the objection, that remote access makes maintenance cheaper. How would you weigh that saving against the cost of attacks?

## Response

The short version: no remote control from the open internet for systems that can cause physical harm, with outbound monitoring still allowed. Regulators set the rules by sector. Enforcement comes through channels that already exist, plus cheap internet scanning. On the trade-off, the real choice is between insecure and secured remote access, not between remote access and none. Weighed that way, the savings argument mostly loses.

### Which systems: tiers based on consequence, not technology

"Take it off the internet" is too blunt. The rule should be: **no inbound control from the public internet**. Outbound monitoring and alarms stay, as we discussed. How strict to be depends on three questions:

1. **What's the worst a remote command could do?** Physical harm, destroyed perishables or medicine, or just inconvenience?
2. **How widely is the same product deployed?** One flaw across thousands of sites means losses all at once.
3. **Is the device still getting security updates?**

| Tier | Examples | Rule |
|---|---|---|
| **1: Safety-critical** | Blood and vaccine storage, pharmacy cold chain, chemical dosing in water treatment | No remote control at all. Changes only on site. Hardware limits on settings. Monitoring outbound only. |
| **2: High loss, widely deployed** | Supermarket and warehouse refrigeration, commercial HVAC | Remote control only through an authenticated gateway with multi-factor login and logging. Never directly exposed. Must run supported firmware. |
| **3: Low consequence** | Home appliances, small single-site equipment | Remote control off by default, turned on only by choice. Security label at sale. |
| **Any tier, unsupported** | Models no longer receiving updates | No remote control, whatever the tier. Monitoring only, or replace. |

The last row matters most, since most hacked units were models the maker no longer updated.

### Who decides

There are two decisions, made at different levels.

**The rules for each tier: sector regulators, using a common technical standard.** Food-safety and health regulators already decide how cold food and medicine must be kept, so they're natural owners. A shared industrial security standard keeps the requirements the same across sectors, so vendors build to one target.

- **In the EU,** much of the machinery exists. The Cyber Resilience Act covers products. NIS2 covers operators, though as I understand it, its food-sector coverage focuses on wholesale and industrial processing rather than retail stores. That gap would need closing.
- **In the US,** CISA mostly advises rather than regulates, and its capacity has shrunk. The workable routes are sector regulators (the FDA for blood and pharmaceuticals) and state food-safety codes, which local health departments already enforce.

**Which tier a site falls in: the operator, checked by someone else.** The operator declares which tier its systems fall in, and the installer or vendor certifies that the setup matches. This puts the knowledge where it lives without needing a regulator at every store.

### Who enforces: four channels

1. **At the point of sale (makers).** Products sold for Tier 1–2 uses must ship closed by default, with remote control off and hardware limits on settings. EU market surveillance under the Cyber Resilience Act can handle this. It's the cheapest point of enforcement: a few makers instead of millions of sites.
2. **Internet scanning (national cyber agencies).** Exposed controllers are visible from the internet; that's how the attackers found them. Agencies can scan the same way, notify owners and escalate to fines if devices stay exposed. France's cyber agency already effectively did this with its advice to disconnect. It's cheap, which matters if US federal budgets keep shrinking.
3. **Existing inspections (health inspectors and auditors).** Inspectors already check fridge temperatures. Adding "no direct internet exposure, supported firmware" to the checklist costs little.
4. **Insurance and liability.** Insurers refuse to pay claims for losses from exposed, unsupported devices, and makers are liable for known flaws they left unfixed. This works even where government capacity is thin, because it runs on private incentives.

### Weighing maintenance savings against attack costs

#### First: compare the right alternatives

The objection treats the choice as remote access versus no remote access. For Tier 2, the real choice is **open remote access versus secured remote access**. A gateway with strong logins keeps nearly all the savings: technicians can still diagnose and fix remotely. What the policy actually costs is only the difference:

**Cost of the policy** = the gateway, its upkeep and a bit of friction, minus nothing, since the savings remain.

Only Tier 1 and unsupported devices lose remote control entirely. For those, the savings argument has to compete with safety-critical consequences or with the fact that the device can't be secured at all.

#### The break-even test

For a given site, keep open access only if its extra savings exceed the expected cost of an attack:

**Extra savings > p × (L + E)**

- **p** = annual probability an exposed device is attacked successfully
- **L** = the owner's loss (stock, cleanup, lost sales)
- **E** = losses to others (patients, customers, spam victims, public response)

To make it concrete, here are **illustrative numbers I've made up, not data**:
- Savings from open access over secured access: about $1,000 a year per store.
- Loss from one night's attack on a supermarket: about $50,000.

Break-even p is then about 2% a year. With roughly 700 French stores hit in a single night, and attacks costing almost nothing to launch at scale, an exposed and unpatched controller plausibly faces odds well above that.

#### Why the operator's own calculation isn't enough

Three adjustments push the social answer further toward securing:

1. **Losses to others (E) are missing.** The operator weighs only its own loss, so it keeps devices exposed at odds where society wouldn't. This is the same gap between private and social benefit as before, now on the operator's side.
2. **Losses all at once cost more than their average.** Ten thousand stores each losing $50,000 on the same night isn't the same as the same total spread over years. It breaks insurance pools and causes regional shortages. Society should count that kind of loss at more than its expected value. The savings are steady and predictable; the losses are lumpy.
3. **Defenses change p.** Once most devices are secured, scanning for the few exposed ones may become less worthwhile for attackers. But until then, being one of many exposed devices is what makes mass attacks pay.

#### Where the savings win

The framework doesn't say "always secure". It says keep remote control where the stakes are low or access is properly secured. Some cases favor keeping more remote access:
- remote rural sites where a technician visit is very expensive and the stock at risk is small,
- equipment where a real breakdown is more likely than an attack and remote repair prevents spoilage.

Those fit Tiers 2 and 3, where secured remote access is allowed.

### The policy in one paragraph

Systems that could cause physical harm or large losses across many sites can't accept control from the open internet. Monitoring stays connected, safety-critical controls stay local, and everything else goes through a secured gateway. Sector regulators set the tiers on a common standard; operators declare their tier and installers certify it. Enforcement runs through makers at the point of sale, agency scanning, existing inspections and insurance. The maintenance-savings objection mostly doesn't apply, because secured remote access keeps the savings. Where it does apply, an operator weighing only its own losses will keep too many devices exposed, which is why this shouldn't be left to each operator.

---

## 11. Prompt

> The macro line says attacks affect trade and growth. How, or would the paper be stronger staying micro?

## Response

I'd keep the paper centered on micro and include a short, disciplined macro section. Two macro channels hold up: trade through regulation, and fiscal policy through public goods. The growth and monetary claims from my first answer are the weakest parts and should be cut or clearly labeled as conditional.

### Why the macro claims are weak as I stated them

- **Scale.** A night of spoiled stock across a few hundred or a few thousand stores is a rounding error for GDP. I haven't seen a credible estimate of total losses from these attacks. If you claim macro effects, a reader will ask for a number you can't give.
- **Monetary policy.** Central banks look through one-off supply shocks. My claim about inflation volatility only applies under the scenario where attacks become frequent and hit many sectors at once. That's a hypothetical, not something that has happened.
- **Growth works against itself.** Security spending and replacing hacked equipment *add* to measured GDP, even though they make people no better off. So the honest growth claim is about welfare, not GDP, and that's an awkward argument to make briefly.
- **Slower uptake of connected technology.** This is plausible, but I have no evidence for it. It was a guess presented as a mechanism.

### The two macro channels that hold up

#### 1. Trade: security rules become trade rules

This is concrete and documented.
- Europe's security and liability rules apply to products sold in the EU, wherever they're made. The new product liability rules apply to products placed on the EU market after 9 December 2026, regardless of where the company is established.
- So a US or Asian controller maker must meet EU security and update requirements to sell there. Compliance costs work like a **non-tariff barrier**. They favor large exporters who can spread the cost, and they push the EU and US further apart on rules, which makes products harder to sell in both markets.

This connects back to market structure: rules that address an externality also raise fixed costs and concentrate the market, now across borders.

#### 2. Fiscal: the public-goods problem at national scale

Also concrete. Warnings, information-sharing and internet scanning are public goods. The US has cut that capacity: CISA has lost about a third of its staff, and the 2027 budget request proposes a further $707 million cut. Europe has gone the other way, using regulation rather than spending. Two features make this a strong macro section:
- It's the micro public-goods argument applied to national budgets.
- It's a real policy difference between countries you can compare, not a forecast.

### How to frame it

The macro section is strongest when it's the micro mechanism scaled up, rather than a separate topic. Something like:

> *The attacks are a micro problem: the makers who set security levels don't bear the cost of failures, and security is partly a public good. At the macro level, that same problem is now being settled through national budgets and through rules on traded products, with the US cutting public provision and the EU regulating products, including imports.*

That keeps the micro analysis as the backbone while still covering macro. It also avoids the claims you can't support.

### If the assignment requires all four macro topics

If you have to cover growth and monetary policy, give each a short, honest paragraph:
- **Growth:** defensive spending raises GDP without raising welfare. Any growth cost comes through slower adoption of connected technology, which isn't yet visible.
- **Monetary:** no effect at the current scale. It becomes relevant only if attacks turn into frequent, correlated supply shocks across sectors.

Stating plainly that an effect is small or conditional is stronger than overclaiming. It also shows you understand the mechanism well enough to know where it stops.

Sources:
- [Orrick: New EU Directive modernizes defective product liability](https://www.orrick.com/it-IT/Insights/2025/06/New-EU-Directive-Modernizes-Defective-Product-Liability-to-Address-New-Technologies)
- [The Next Web: Trump's FY27 budget would cut $700M from CISA](https://thenextweb.com/news/cisa-budget-cut-700-million-trump-fy27)
- [TechTarget: CISA and partners face budget overhauls, cuts](https://www.techtarget.com/news/News-brief-CISA-and-partners-face-budget-overhauls-cuts/836560/)

---

## 12. Prompt

> You seem to neglect the idea of all of the spyware that has gotten into people's homes via internet connected devices. This is often used for fraud and espionage.
>
> Also isn't there a way to get into a device even if it is trying to be outbound only it still has to accept some kinds of information packets to be sent inbound? I'm pretty sure that any connection to the internet could be used by a hacker to get into the device.

## Response

You're right on both counts, and both change parts of the analysis.

### 1. Spyware and fraud through home devices

I focused on commercial refrigeration and physical damage and left out the larger, older problem: compromised devices in people's homes used for fraud and espionage. It's a big problem:

- **Malware installed before purchase.** BADBOX began as Android devices compromised with backdoor malware prior to purchase. Its successor, BADBOX 2.0, spanned more than 10 million devices in 222 countries and territories in 2025. Most infected devices were made in China.
- **It's still going.** Google announced on November 2, 2026, that it had worked with partners to dismantle a botnet of more than 1.3 million Android TV boxes. Weeks later, researchers reported a third version, BADBOX 3.0, generating roughly 40 billion fraudulent ad requests a day at its peak.
- **Renting out home connections.** The same boxes rent out the owner's home connection to "residential proxy" networks, which criminals use to make attacks look like ordinary household traffic.
- **Espionage.** In April 2026, the UK's National Cyber Security Centre warned that hackers linked to Russia's GRU military intelligence were hijacking home and small-business routers. By tampering with their DNS settings, they redirected users to fake websites to steal passwords and personal details.

#### What it adds to the economics

It strengthens the argument rather than changing it, and in three ways it's a cleaner case than the fridges:

1. **The owner often never notices.** A hacked freezer fails visibly. An infected TV box works perfectly while it commits ad fraud, launders attack traffic or steals passwords. Nearly all the harm lands on others: advertisers, fraud victims, espionage targets. With almost no private cost, owners have almost no reason to act. The gap between private and social cost is larger here than in the fridge case.
2. **A "lemons" market.** Buyers can't tell a clean cheap box from an infected one, so price competition rewards the cheapest, and sometimes the cheapest is cheap *because* it ships with malware that earns the maker money. This is Akerlof's market for lemons, made worse because the seller profits from the defect.
3. **Liability can't reach the makers.** Many of these makers are overseas and hard to sue, so the liability fix from earlier doesn't work for them. The tools that do work are at the border and on marketplaces: import restrictions, certification requirements, and making online marketplaces liable for what they sell.

Point 3 helps the macro section. It makes the trade channel concrete: device security becomes a trade and national-security question, not just a consumer-protection one.

### 2. Can "outbound-only" devices still be hacked?

Mostly yes. My earlier description was too generous. A device that sends data out over a normal two-way connection still has to accept responses coming back. Every packet it accepts is a possible way in.

#### What outbound-only does and doesn't do

**What it does:** it blocks *unsolicited* inbound connections. With no service listening on an open port, an attacker can't scan the internet, find the device and log in directly, which is exactly how the fridge attacks worked. This cuts the attack surface enormously, from anyone on the internet to a much smaller group.

**What it doesn't do:** it leaves several ways in.
- **Impersonating the server.** If an attacker can redirect the device to a fake server, the device willingly connects and accepts malicious responses. The GRU router campaign worked this way, through tampered DNS settings.
- **Taking over the vendor's server or cloud.** Many "outbound-only" devices check the vendor's cloud for commands. That's still remote control, just routed through the cloud. Anyone who controls the cloud account or the vendor's servers controls the devices. With access to the manufacturer's cloud account, someone could control the refrigerator from anywhere in the world.
- **Flaws in how the device reads responses.** Bugs in the code that processes incoming responses can let a malicious reply take over the device.
- **Malicious updates.** If the update channel is compromised, the device installs the attacker's software itself, as with the malware that came preinstalled in BADBOX.

#### What does give true one-way protection

Two things that are physical rather than software settings:

1. **A data diode.** This is hardware that can physically send data in only one direction. Nothing can come back, not even acknowledgments, so there is no response to exploit. The trade-offs: the protocol must work without replies, and updates have to be installed on site.
2. **Physical separation.** A separate monitoring sensor with no physical connection to the controller. Even if the sensor is fully hacked, it has no way to send commands to the refrigeration controls.

So the correct claim is: **any two-way connection can be an attack path. Software-only "outbound-only" shrinks that path a lot but doesn't close it. Only one-way hardware or physical separation closes it.**

#### What this changes in the economics and the policy

- **The vendor's cloud concentrates risk.** If every device takes orders from one vendor cloud, breaking into that cloud gives control of all of them at once. That's the many-sites-at-once risk again, now sitting at the vendor. It strengthens the case for maker liability, because the vendor controls the weakest point.
- **Tier 1 should require hardware.** For safety-critical systems, "outbound-only" should mean a one-way hardware link or a physically separate sensor, not a software setting.
- **Tier 2 is about reducing risk, not removing it.** Secured gateways and software outbound-only lower the chance of attack (the p in the break-even formula). They don't make it zero, so the policy still needs liability and hardware safety limits as backstops.

For the paper, both points fit the same thesis. Whether it's a freezer or a TV box, the people who choose how secure a device is aren't the ones who pay when it fails. Home devices are the extreme case, because the owner often doesn't pay at all.

Sources:
- [FBI IC3: BADBOX 2.0 public service announcement](https://www.ic3.gov/PSA/2025/PSA250605)
- [Help Net Security: Infected TV boxes in BADBOX 3.0](https://www.helpnetsecurity.com/?p=391971)
- [Help Net Security: BADBOX 3.0 rents out home internet](https://www.helpnetsecurity.com/2026/11/23/badbox-3-0-ad-fraud-operation/?from=kiberboloid)
- [Krebs on Security: Tech firms dismantle botnet that turned 1.3M TV boxes into proxies](https://krebsonsecurity.com/2026/11/tech-firms-dismantle-botnet-that-turned-1-3m-tv-boxes-into-proxies/)
- [Al Jazeera: If hackers can take over a supermarket fridge, what else is at risk?](https://www.aljazeera.com/news/2026/11/11/if-hackers-can-take-over-a-supermarket-fridge-what-else-is-at-risk)
- [Notizie.it: Protect your connected fridge](https://www.notizie.it/en/5-essential-measures-to-protect-your-connected-fridge/)

---

## 13. Prompt

> "Why the macro claims are weak as I stated them"
> Is it a macro problem when the hackers get into government infrastructure or military? Is the hacking of ships used for shipping being hacked and not being able to pull into ports because the port authorities are concerned the ships software might infect other systems?

## Response

Yes to the first question, with conditions. On the second, the reporting shows a real problem, but slightly different from how you've put it. Both point to a better macro section than the one I suggested.

### When is a cyberattack a macro problem?

What matters isn't whether the target is government or private. It's whether the attack hits something the rest of the economy depends on. An attack becomes a macro issue when it meets one or more of these conditions:

1. **It hits a chokepoint.** A few nodes carry a large share of the economy's flows: ports, pipelines, power grids, payment systems. Disrupting one spreads to every business that depends on it. A hacked supermarket hurts that store; a hacked port slows trade for a whole region.
2. **It hits many places at once.** One flaw in a widely used system. This is the same feature that made the fridge attacks unusual.
3. **It lasts.** A few hours are absorbed by inventories. Weeks are not.
4. **It changes government budgets or national security.** That's the fiscal channel.

**Government and military targets** become macro mainly through the fourth condition. Spending on defense and cyber resilience is fiscal policy, and military readiness is a public good. They meet the first condition only if a core function is disrupted for a meaningful period, such as tax collection, benefit payments or customs.

**Ports and shipping** meet the first three conditions directly, which is what makes them the strongest macro case.

### The ships: what's actually happening

I couldn't find confirmed reports of ports **refusing** ships because of fears of infection. What's documented is close to it: authorities **holding and inspecting** hacked ships before letting them in.

- **The VL Prosperity.** This supertanker, carrying about 2.3 million barrels of oil, reportedly suffered a cyberattack on Aug. 7 near the Strait of Gibraltar on its way to Galveston, Texas. The Coast Guard and FBI boarded it in the Atlantic. Investigators spent four days aboard assessing the ship's systems before it reached a US port. Part of their focus was whether infected IT systems were connected to propulsion, navigation and other critical safety systems.
- **More incidents followed.** The Coast Guard confirmed that two Texas-bound fuel tankers were compromised. A third reported attack in the Mediterranean is unconfirmed; the Italian Coast Guard reported only a systems malfunction.
- **New screening.** US officials are monitoring at least 20 fuel tankers, and the Coast Guard now asks vessels about to enter US ports to report cyber incidents.
- **The AI angle.** Cybernews reports that Iran-linked hackers were found using Anthropic's Claude to probe US Navy and commercial shipboard systems. That's the model I run on. I can't verify the report beyond the article, but it's directly relevant to your paper's AI thread.

Your concern is the right one: authorities are worried about what an infected ship could do in port. The current response is inspection before entry, not refusal. Either way, the economic effect is similar.

### Why this is a stronger macro case than the fridges

#### Trade: delay costs money

Trade is time-sensitive. Economists find that each extra day in transit is worth roughly 0.6–2.1% of the goods' value, from Hummels and Schaur's work, cited here from memory, so check the source. That means:

- A four-day hold on a tanker works like a tax on its cargo.
- Routine cyber screening of ships adds delay even when nothing is found. Security itself becomes a trade cost, much like customs inspections after 9/11.
- Port attacks already cause this. A 2026 attack on North Carolina's ports delayed gate openings and forced staff to process cargo manually. The 2017 NotPetya attack disrupted Maersk for weeks, at an estimated cost of up to $300 million.

#### Energy: the tankers were heading to the Gulf Coast

Tankers headed for Texas tie cyber risk to energy supply and prices. A serious incident at a major oil export hub would be a real supply shock. The Port of Corpus Christi, the largest US crude export hub, faces hundreds to thousands of attack attempts a day with a cybersecurity team of three people. That's a chokepoint defended like a small business, which is the public-goods problem from earlier in concentrated form.

#### Fiscal and defense

Coast Guard and FBI teams boarding ships at sea is government spending on cyber defense, at the same time as CISA is being cut. That fiscal tension is now concrete, not hypothetical.

### Revising my earlier advice for the paper

I said the macro section should stay small because the fridge attacks are too small to matter for the macro economy. That's still true of fridges, but the solution is to change the example, not drop macro:

- **Micro core: the fridges.** Who sets security levels, who pays when it fails, the gap between private and social costs, liability.
- **Macro extension: chokepoints.** The same incentive problem at ports, ships and energy infrastructure, where disruption spreads through trade and energy supply, and where fiscal policy and screening rules are already responding.

A thesis along these lines would connect them:

> *The same mismatch between who sets security and who bears the losses runs from a supermarket freezer to an oil tanker. At small targets it's a micro problem of misplaced costs. At chokepoints like ports and shipping, it becomes a macro problem, raising trade costs, threatening energy supply and pulling public budgets into defense.*

This keeps your strongest micro analysis, gives the macro section real, documented events rather than speculation, and makes the AI angle concrete through the reported use of AI to probe ship systems.

Sources:
- [Security Affairs: Cyberattacks on oil tankers put maritime critical infrastructure at risk](https://securityaffairs.com/199280/hacking/cyberattacks-on-oil-tankers-put-maritime-critical-infrastructure-at-risk.html)
- [Maritime Executive: The VL Prosperity breach](https://maritime-executive.com/article/the-vl-prosperity-breach-what-u-s-cybersecurity-rules-already-require)
- [Cybernews: 3rd tanker hack](https://cybernews.com/news/fbi-fuel-tanker-attacks-hackers-gain-control-critical-systems/)
- [Cybernews: Suspected cyberattack on 3rd tanker, US monitoring 20 ships](https://cybernews.com/news/iran-tanker-cyberattacks-us-ships-monitored/)
- [Cybernews: North Carolina ports cyberattack](https://cybernews.com/news/north-carolina-ports-cyberattack-disrupts-cargo-supply-chain-risk/)
- [Newsweek: Cyber attacks bombard US ports](https://newsweek.com/cyber-attacks-bombard-us-ports-hacks-12755704)
- [Latin Times: US ports, cyberattacks and maritime security](https://www.latintimes.com/us-ports-cyberattacks-ai-maritime-security-601720)
