The [Victoria 2 manual](https://steamcdn-a.akamaihd.net/steam/apps/42960/manuals/Victoria2_onlinemanual_English_USA.pdf?t=1568016704) is quite outdated. This is not meant to replace it, nor it is meant to be an exhaustive list of the game mechanics. This page is meant to explain new mechanics introduced in HPM and changes to existing vanilla or inherited NNM mechanics, in no particular order. It's also not meant to be an exhaustive list of all the changes, but aims to highlight the important ones. **This page is under construction**.
***
# The Debt System

In Victoria 2, the AI is quite reluctant to save money. Unless the country is making a ton of profit, the AI spends all its money, frequently going into debt. This isn't generally a problem, as countries accruing debt is nothing new, but a bug in the game means that if there's an event where they lose money and they do not have enough money to cover that expense, they immediately go bankrupt, which comes with dire consequences. That could be dealt with by making the AI avoid choosing options where they lose money if they do not have the necessary amount, but due to the aforementioned propensity to avoid saving money, they end up being excluded of a _lot_ of things, often important things like building the Suez Canal.

HPM's debt system fixes that problem. Every time the AI needs to spend money, it contracts a "debt" **_if_** they do not have enough money to pay it upfront. This debt is paid automatically by the AI as it earns money, in installments, and there is no interest applied to it. The debt system also applies to goods, so the AI can owe things such as artillery or steam convoys.

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/65417658-d82e8280-ddfa-11e9-8689-1e33d79f3bd9.png" alt="An example of an event included in the debt system" align="right" width="344"/>

Since I try to avoid giving the AI an exclusive advantage, the debt system is also available for the player. Decisions or event options that require the player's money will show, in **_red_**, a message saying **"Pay or owe _n_ £"**. 

If the player has the money, the game will take as much as necessary and the amount will be shown in the tooltip. If the player doesn't have the money, no amount will be shown in the tooltip and the player will enter the debt system. With the goal of reducing event spam, payments made by the player will be processed by the AI, **_automatically and without warning_**, as money becomes available. From the player's perspective, their savings will vanish little by little until the debt is paid. **Keep that in mind when incurring debt**.

# Treaty Ports

<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66046200-918d0680-e525-11e9-9d97-4c15a4eba750.png" alt="Punitive Expedition CB" align="right" width="329"/>
</div>


Treaty ports are provinces that can be taken using a special CB called _**"Punitive Expedition"**_. The CB is unlocked with an eponymous invention under "Naval Plans" that requires the country to **be at least a secondary power, have more than 250,000 pops, at least 25 military score and 20 ships**. Once invented, **to use the CB you need at least 10 ships and 10 military score, you cannot be disarmed and you need a province with a naval base**.

Punitive expeditions are mainly won through battles and blockades. Once won, the loser will pay you reparations for 5 years based on their income, and _the winner can pick one of the available provinces_ of the loser, from a _predetermined_ list. _**The winner has 30 days to pick one eligible province.**_ The CB can **only** be used against **uncivilized** nations. If they lose all eligible provinces before you choose one, you will only get monetary reparations. **Picking a province is done through decisions.** The decisions tab will show all eligible provinces as decisions and once you choose one, you will get the province and all the other options will disappear.


<div style="float:right;margin:0 0 1em 1em;">
<img src="https://user-images.githubusercontent.com/10909718/66046126-60acd180-e525-11e9-8454-5d7204246fd4.png" alt="Punitive Expedition CB" align="left" width="344"/>

The Chinese treaty ports of Macao, Hong Kong and Kwangchowan can produce _Precious Goods_ after they are conquered by a foreign power. This is mean to represent the very lucrative trade with mainland China that these ports enabled. These will revert to normal RGO's if they are owned by China again. Kwangchowan will only flip its RGO if Hong Kong has not flipped and vice-versa for Hong Kong - they are meant to represent entry points for commerce into the densely populated region of south China, but the first open ports are the most profitable ones. Treaty ports have an event to change RGO to one chosen by the conqueror. The options are usually cash-crops in line with what's produced in the region, taking into consideration the climate.

The possible provinces that can be picked as treaty ports are:

| Qing Empire | Far East | Middle East and Arab Gulf |  Africa  |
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

# Commissioning Warships

# Dismantling Nations

# Coring System

# Government Changes
**Theocracies**

**Constitutional Crisis**

**Totalitarianism**

**Jingoism and Propaganda**

# New Party Policies

# Swiss Neutrality

# Casus Belli

# Slavery Changes

# Serfdom

# New Reforms

# Colonization and Colony Organization
**The Congo Conference**

# Pop Manipulation

# Economy and RGO Changes

# Bankruptcy and Seizing the Canals

# Monuments and their destruction

# Rebels

# Restrictions to Conquer States based on population