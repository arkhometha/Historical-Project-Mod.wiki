The [Victoria 2 manual](https://steamcdn-a.akamaihd.net/steam/apps/42960/manuals/Victoria2_onlinemanual_English_USA.pdf?t=1568016704) is quite outdated. This is not meant to replace it, nor it is meant to be an exhaustive list of the game mechanics. This page is meant to explain new mechanics introduced in HPM and changes to existing vanilla or inherited NNM mechanics, in no particular order. It's also not meant to be an exhaustive list of all the changes, but aims to highlight the important ones. **This page is under construction**.
***
# 1. Mod Options

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66112362-fc444d80-e5ca-11e9-9afa-2ca5e859f0cb.png" alt = "Options Decision" align="right" width="344"/>

A few possibilities were excluded from HPM as they were decided to be too outlandish to be considered a realistic outcome. While I do try to take into consideration plausible alternate outcomes, some stuff that was made in the past doesn't necessarily fall in the "plausible" category for me. Everyone has a different opinion of what is "plausible" though, and player choice important, so the simple stuff in this category, among other rule tweaks, were grouped under the "Options" decision that is active until 1837 rolls in.

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66112553-63fa9880-e5cb-11e9-93db-f9f7e79b7f63.png" alt = "Options Decision Image" align="left" width="107"/>

Once you take the _"Show Options Decisions"_ decision, a slew of other options will show up lower in your decisions tab. For ease of reading, **they are all marked with the same image (the light bulb image to the left)** and start with the "Option:" line. You can take any number of them but be aware _you cannot reverse your choices_ - so to reset your options, you need to start a new game (or do some creative save editing, which is outside the scope of this wiki). 

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66112888-f733ce00-e5cb-11e9-8e52-53b933530348.png" alt = "Examples of Options Decision" align="right" width="244"/>

Only _one_ player can pick options at a given time. So in a multiplayer game, it's important to decide on the person responsible to pick the optional rules. Once they take the decision to show the options, all other players will be unable to do it - until the player who took the decision close it using the _"Hide 'Options' Decisions"_ decision. That can be used to enforce a set of rules too - the player who picks the options that everyone agrees on can simply not use the aforementioned decision to "hide" the options. After 1836, all "option" related decisions disappear and the rules chosen will be the ones used in the game.

Options are not "vanilla" HPM and may cause strange or unpredictable behavior (disabling Anarcho-liberals, for example, will probably empower the liberal support throughout the game). They are also not "officially" supported, meaning I won't build up on them or add new things related these options. I will guarantee they work, so bugs will be fixed as they are reported, but that's the extent of my involvement.

**The possible options are: _Unlock Crisis in 1870_, _Enable Crisis from the Start_, _Enable Scrapped Vanilla/NNM Tags_, _Enable Easter Eggs_, _Disable Workplace Events_, _Disable the Bankruptcy Events_, _Spawn Occitania_, _Enable the EIC Minimod_, _Disable Starting Party Loyalty_, _Disable Mobilization Bug Fix_, _Disable Trade Policy Decisions_ and _Enable Localized Province Names_.**

# 2. New Mechanics

## 2.1. The Debt System

In Victoria 2, the AI is quite reluctant to save money. Unless the country is making a ton of profit, the AI spends all its money, frequently going into debt. This isn't generally a problem, as countries accruing debt is nothing new, but a bug in the game means that if there's an event where they lose money and they do not have enough money to cover that expense, they immediately go bankrupt, which comes with dire consequences. That could be dealt with by making the AI avoid choosing options where they lose money if they do not have the necessary amount, but due to the aforementioned propensity to avoid saving money, they end up being excluded of a _lot_ of things, often important things like building the Suez Canal.

HPM's debt system fixes that problem. Every time the AI needs to spend money, it contracts a "debt" **_if_** they do not have enough money to pay it upfront. This debt is paid automatically by the AI as it earns money, in installments, and there is no interest applied to it. The debt system also applies to goods, so the AI can owe things such as artillery or steam convoys.

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/65417658-d82e8280-ddfa-11e9-8689-1e33d79f3bd9.png" alt="An example of an event included in the debt system" align="right" width="344"/>

Since I try to avoid giving the AI an exclusive advantage, the debt system is also available for the player. Decisions or event options that require the player's money will show, in **_red_**, a message saying **"Pay or owe _n_ £"**. 

If the player has the money, the game will take as much as necessary and the amount will be shown in the tooltip. If the player doesn't have the money, no amount will be shown in the tooltip and the player will enter the debt system. With the goal of reducing event spam, payments made by the player will be processed by the AI, **_automatically and without warning_**, as money becomes available. From the player's perspective, their savings will vanish little by little until the debt is paid. **Keep that in mind when incurring debt**.

## 2.2. Treaty Ports

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66046200-918d0680-e525-11e9-9d97-4c15a4eba750.png" alt="Punitive Expedition CB" align="right" width="329"/>
</div>


Treaty ports are provinces that can be taken using a special CB called _**"Punitive Expedition"**_. The CB is unlocked with an eponymous invention under "Naval Plans" that requires the country to **be at least a secondary power, have more than 250,000 pops, at least 25 military score and 20 ships**. To use the CB once you have the necessary invention, the country will need **at least 10 ships and 10 military score, cannot be disarmed and needs a province with a naval base**.

Punitive expeditions are mainly won through battles and blockades. Once won, the loser will pay you reparations for 5 years based on their income, and _the winner can pick one of the available provinces_ of the loser, from a _predetermined_ list. _**The winner has 30 days to pick one eligible province.**_ The CB can **only** be used against **uncivilized** nations. If they lose all eligible provinces before you choose one, you will only get monetary reparations. **Picking a province is done through decisions.** The decisions tab will show all eligible provinces as decisions and once you choose one, you will get the province and all the other options will disappear.


<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66046126-60acd180-e525-11e9-8454-5d7204246fd4.png" alt="Punitive Expedition CB" align="left" width="344"/>

The Chinese treaty ports of Macao, Hong Kong and Kwangchowan can produce _Precious Goods_ after they are conquered by a foreign power. This is meant to represent the very lucrative trade with mainland China that these ports enabled. These will revert to normal RGO's if they are owned by China again. Kwangchowan RGO will change only if Hong Kong's RGO is not "precious goods" and vice-versa for Hong Kong - they are meant to represent different entry points for commerce in the densely populated region of south China, but the first open port is the most profitable one. Treaty ports have an event to change RGO to one chosen by the conqueror. The options are usually cash-crops in line with what's produced in the region, taking into consideration the climate.

The possible provinces that can be picked as treaty ports are:

| Qing Empire | Far East | Central Asia and Arab Gulf|  Africa  |
|:-----------:|:--------:|:-------------------------:|:--------:|
|  Hong Kong  |   Cheju  |           Qeshm           |   Ifni   |
|    Macao    | Tsushima |           Gwadar          | Zanzibar |
|   Shanghai  |   Sado   |          Socotra          |          |
|   Qingdao   |          |                           |          |
|    Lushun   |          |                           |          |
|    Weihai   |          |                           |          |
|   Jiaxing   |          |                           |          |
|    Taibei   |          |                           |          |
|    Tainan   |          |                           |          |
|    Hainan   |          |                           |          |
| Kwangchowan |          |                           |          |
|    Ningbo   |          |                           |          |


**Note: Do not wage two Punitive Expeditions wars against two different countries at the same time. Because of the way the system works, there's a chance that when you peace out you will only be able to pick a single treaty port of one the two countries, instead of one from each.**

## 2.3. Monument Destruction

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66124525-e93e7700-e5e4-11e9-9f04-5a2e3654656a.png" alt="Monument Destruction" align="right" width="344"/>

Two "monuments" exist in the mod - the palace of Westminster, represented by the Big Ben, and the Eiffel Tower. There are others (such as the statue of Liberty) but what makes these "special" is the fact that they have sprites in the game and thus are clearly visible. These two monuments are built (or renovated), appear in the map and the player has the choice of destroying them. The decision shows up when you control the appropriate provinces (Paris/London) during a war and you have an authoritarian government (any dictatorship or absolute monarchy).

To take the decision, among other requirements, there are certain techs and having a unit in the province with the monument. The result is a good amount of infamy for the one who takes the decision, but the country that loses the monument gets 25 War Exhaustion, loses 10% of their prestige and get some militancy and consciousness.

In the future these decisions may be expanded to other monuments. If they are, this section will be updated.

## 2.4. Warship Commissions

## 2.5. Dismantling Nations

## 2.6. Vassal Payments

# Coring System

# Buildings
* Time to build
* Battle damage
* Disrepair

# Government Changes
**Theocracies**

**Constitutional Crisis**

**Totalitarianism**

**Jingoism and Propaganda**

* Fascists and losing accepted cultures

* Native Assimilation

* Trade Policy

* Border Policy

* Two Party System

* Small (literate) country bonus

# New Party Policies

# Swiss Neutrality

# Casus Belli

# Slavery Changes

# Serfdom

# New Reforms

# Crisis Restrictions

# Literacy and Starting Goods/Money

# Colonization and Colony Organization
**The Congo Conference**

# Pop Manipulation

# Economy and RGO Changes

# Bankruptcy and Seizing the Canals

# Rebels

# Restrictions to Conquer States based on population

# Substates
* What they represent
* Not being able to take debts or fight for independence

