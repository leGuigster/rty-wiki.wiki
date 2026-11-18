# Pre Basho

## [Readying](#readying)

* Did Rikishi win **[\#Special Prizes](Guide-Main#special-prizes)** last Basho?

| Number of special prizes | Reward |
| :---: | --- |
| 1 Special Prize | +1 Training Point |
| 2 Special Prizes | above + 1 Recovery Die (if not already owned) |
| 3 Special Prizes | above + 10 Focus Points |

* Yusho or Jun Yusho?

|  | Reward |
| - | - |
| Makuuchi Yusho | +2 Training Points (stacks with other bonuses) |
| Makuuchi Jun Yusho | +1 Training Point (stacks with other bonuses) |
| Juryo/Makushita Yusho | +1 Training Point (stacks with other bonuses) |

* Check **[\#Base Die](Guide-Main#base-die)**

  * Capped by division?

    * Juryo = b24

    * Makushita = b22

* Degeiko?

  * 60 Degeiko = 12 Focus Points

  * Otherwise 1 FP for every 5 matches

* Jungyo rewards?

* Rest?

  * 1 TP = recover 40% Fatigue

  * Recovery Die = recover **4d10 ir4** Fatigue

* **[\#Stat Line legal](Guide-Main#stat-line-legality)**, even with injuries?

* Check Heya Bonus (applied automatically)

* **[Oyakata Bonus](Guide-Main#oyakata-bonus)**?

  * Makuuchi = 2 FD worth of FP -> +8 Focus Points (or +10 for Yokozuna/Ozeki if no F2B/F2D perk, or +6 FP if F2C in Jueryo or below)

  * Juryo = +2 Momentum (stacks with other Momentum)

  * Makushita = +1 Training Point

* **[\#Momentum](Guide-Main#momentum)**?

* TP Threshold?

| Total TP Spent | Cost to Raise Attribute |
| :---: | :---: |
| 0-12 | 1 |
| 13-36 | 2 |
| 37+ | 3 |


The columns **MUST** be split between each threshold for the sheet to calculate correctly!

# During the Basho

## [Match Logging](#match-logging)

* Did link jump to correct Rikishi cell?


**Codes**

| Code | Description |
| :-: | - |
| **Y1-Y4, N1-N4, K1-K4, <br>T1-T4, O1-O4** | Kimarite Codes |
| **\[kimariteCode\]x** | Win by Spec variant (roll of 90+), e.g. K1a |
| **CRIT** | Win by Crit Tachiai |
| **R** | Win by Reversal / _gyoji gunbai sashichigae_ |
| **F** | Fusen win/Fusensho |
| **L** | Loss by kimarite or Fusen loss/Fusenpai |



## [\#Base Die Drop](#base-die-drop)

* Check Rikishi stats against bot

* Touch purple. Deduct Base Fatigue value from *previous basho* by 10, add Note with the changes.

* Add +1 to **Base Level Reduction** cell

* Ask another Gyoji to double-check

------------------------------------------------------------------------

## [Slohyo](#slohyo)

* Check version of Gyoji Tool in [*\#gyoji-quick-links*](https://discord.com/channels/600253054314348582/635745455183233035/1539634748186435604)

* Are the Slohyo responses valid? Tachiai links properly into chosen Kimarite?

* Do Rikishi stats in Master Sheet and Bot match?

* Double-check Focus Points, Injury Threshold, Fatigue (Matta Gremlins strike again?)


Run Slohyo

* Matta? (difference of 0-2)

* CRIT Tachiai? (difference of 50+)

* Critical defense? (difference of 50+)

Past Round 2?

* 24 hours to submit **Slohyo Form Part 2**, announce in *\#bout-deadlines*

* Forms submitted before deadline?

  * If one Rikishi submits form and opponent doesn't, **F** Fusensho for Rikishi, **L** loss for opponent

    * Focus Dice, Fatigue Dice, Injuries as normal

  * If neither submits forms, **L** loss for both

    * Deduct for Focus Dice, Fatigue Dice, Injuries as normal

- Mono-ii? (difference of 0-2 between attacker and defender, with attacker winning)

End Slohyo

- Any injuries? In *\#training-and-injury-rolls*:

  * `!injure shikona fatigue=# injuries=#` (omit injuries=# if only one injury to roll)

- Deduct Focus Points for Focus Dice used
- Add Focus Point for victory
- Add Round Fatigue for both rikishi
- Add Fatigue for Fatigue Dice used
- Post results in *\#match-recording* and link to the match

------------------------------------------------------------------------

# Post Basho

## Prizes and Yusho codes


**Yusho**

| Code | Description |
| :-: | - |
| **Y** | Makuuchi Yusho |
| **JY** | Makuuchi Jun Yusho |
| **JC** | Juryo Yusho |
| **MsC** | Makushita Yusho |
| **SdC** | Sandanme Yusho |

**Prizes**

| Code | Description |
| :-: | - |
| **O** | Outstanding Performance / Shukunsho |
| **F** | Fighting Spirit / Kantosho |
| **T** | Technique / Ginosho |
| | **Shimpan's Recognition** does not have a code and must be added to Focus Points manually. |

## Kensho

* +100 Kensho per solo commentated bout

* +50 Kensho per duo/multi-commentated bout

* Additional amount decided by the Big Boss

## Mochikyukin

* Leave it to the Big Boss

## [Training Rolls](#training-rolls)


**4d40 t(X) + 3 + (Bonuses)**


X = training roll threshold based on \# of basho completed (for more details, see: **[Guide:Main#Training Rolls](Guide-Main#training-rolls)**)

| Basho Completed | Threshold Value (X) |
| :---: | :---: |
| 0-1 | 10 |
| 2-3 | 11 |
| 4-5 | 13 |
| 6-7 | 15 |
| 8-10 | 18 |
| 11-13 | 21 |
| 14-16 | 25 |
| 17-19 | 30 |
| 20+ | 36 |

Training Roll Bonuses (cumulative) 

| Bonus | Condition |
| :---: | --- |
| +0 | None (default value) |
| +1 | Juryo / Makushita / Sandanme Yusho |
| | Makuuchi Jun Yusho |
| | Makuuchi Special Prize |
| +2 | Makuuchi Yusho |

### Mid's middling flowchart

Kosho?

* No roll.

Kyujo? Auto-Kyujo?

* Check number of matches completed (see: **[Guide:Main#Kyujo](Guide-Main#kyujo)**)

Completed 20th or beyond basho?

* No roll. Flat 2 TP for Degeiko.

Yusho?

* **Makuuchi Yusho** = 4d40 t(X) + 5

  * And Special Prize? = 4d40 t(X) + 6

* **Makuuchi Jun Yusho** = 4d40 t(X) + 4

  * And Special Prize? = 4d40 t(X) + 5

* **Juryo/Makushita Yusho** = 4d40 t(X) + 4

Special Prize without Yusho?

* = 4d40 t(X) + 4

New Rikishi?

* **b20** = minimum 5

* **b21** = minimum 4

Perks?

* check against <https://github.com/leGuigster/rty-wiki/wiki/gyoji-guide/#perks>

Training Roll Perks

| Perk Code | Description | 
| :---: | --- | 
| T1a | -1 t on each training roll | 
| T1b | -1 t bonus when earning a prize | 
| T1c | -1 t on KK, +1t on 7-8, +2 t on 6-9 or worse | 
| T2a | add +ir3 to training rolls | 
| T2b | add +r3 (not +ir3) to training rolls |
| T2c | 4 TP floor until you reach b25 | 
| T2d | 5 TP protection extends until you reach b22 | 


everyone else

* **4d40 t(X) + 3**

<!-- **Recovery rolls are not used anymore, this section is obsolete**

## [Recovery Rolls](#recovery-rolls)


**2d50 t33 +1**

- double-check Injuries taken against *\#match-recording*

Kyujo? Auto-Kyujo?

* Fewer than 11 matches completed = 2d50 t33

* Fewer than 8 matches completed = no roll

- outstanding Temporary Injuries carried over to next Basho

Permanent Injuries?

* every 5 Temporary Injuries taken to a single stat = 1 new Permanent Injury

* new Permanent Injuries not implemented until Master Sheet rolled over

Base Die?

* 15 unique injuries = lose 4 basho worth of progress on base die

* after the first drop, every 10 unique injuries = lose 4 basho worth of progress on base die

-->


# [Perks](#perks)

A Prestiged Rikishi has six available slots with which to purchase Perks.

Only one variant of a perk (ending with a letter, e.g. S1 _A_, S1 _B_ etc..) can be bought.

**_Note_**: 
- Perk codes have to be all caps when using the command `!perks shikona [perk code(s)]`
- Perk codes have to be entered with the lower case variant in the master sheet (e.g. **F1a** instead of the all caps **F1A** in the bot)

| Group | Code | Cost | Effect |
| --- | --- | --- | --- |
| Stat Bonus | S1A | 4000 | Stat Bonus +1 (applied in 1st Basho) |
|  | S1B | 7200 | Stat Bonus +2 (applied in 1st Basho) |
|  | S1C | 13000 | Stat Bonus +3 (2 applied in 1st Basho, 1 applied in 2nd Basho)<br>**costs 2 perk slots** |
|  | S1D | 23500 | Stat Bonus +4 (2 applied in 1st Basho, 1 applied in 2nd and 3rd Basho)<br>**costs 2 perk slots** |
|  |  |  |  |
| Training Roll Modifiers 1 | T1A | 44000 | -1 t on each training roll |
|  | T1B | 15000 | -1t When earning a special prize |
|  | T1C | 8500 | -1t on KK, +1t on 7-8, +2 t on 6-9 or worse |
|  |  |  |  |
| Training Roll Modifiers 2 | T2A | 52500 | add +ir3 to training rolls |
|  | T2B | 16000 | Add +r3 (not +ir3) to training rolls |
|  | T2C | 12500 | Until you reach base 25, the lowest training roll you can receive is 4TP |
|  | T2D | 5000 | Until you reach base 22, the lowest training roll you can receive is 5TP |
|  |  |  |  |
| Fatigue | F1A | 4000 | No basho fatigue if injured during basho |
|  | F1B | 12500 | Gain round fatigue one round later. |
|  | F1C | 25000 | Fatigue die costs only 6% fatigue. |
|  |  |  |  |
| Momentum | M1A | 7000 | Heya bonus grants an additional +1 stat |
|  | M1B | 7000 | Earning a prize or JY in Makuuchi grants an additional +1 momentum |
|  | M1C | 20000 | You earn an additional +1 Momentum when ranked at Sanyaku |
|  |  |  |  |
| Focus | F2A | 7000 | Five free focus points to start each basho |
|  | F2B | 35000 | Focus dice cost does not increase for Yokozuna or Ozeki |
|  | F2C | 5000 | Focus dice cost reduced to 3 FP in Juryo and below |
|  | F2D | 15000 | Focus dice cost does not increase for Ozeki |
|  |  |  |  |
| Sansho | P1 | 8500 | On promotion to Juryo you get an additional 4d40 t20 training roll.<br>Floor of 1 |
|  | P2 | 8500 | Each time you reach a career high rank, you earn an additional FD |
|  | P3 | 8500 | On reaching base 23 you earn a recovery die |
|  |  |  |  |
| Threshold | I1A | 75000 | Injury Threshold is 3 higher than usual |
|  | I1B | 35000 | Injury Threshold is 2 higher than usual |
|  | I1C | 10000 | Injury Threshold is 1 higher than usual |
|  |  |  |  |
| Achievements | A1 | 10000 | Resting restores 45% fatigue instead of 40% |
|  | A2 | 8500 | Additional 1 momentum earned at career high rank.<br>Repeat rank does not count |
|  | A3 | 8500 | Once per base die, you may ignore an injury. |
|  |  |  |  |
| Makushita Tsukidashi | M2 | 15000 | Full stats can be applied in first basho<br>To be bought with S1C or S1D |
|  |  |  |  |
| Kabu | K1 | 42000 | A retired Player can begin their own heya |

<!-- 

THIS SECTION IS A WORK IN PROGRESS - not published yet

# Manual bout

Manual bout

If the bot crashes during a bout and the original bout cannot be replicated (e.g. at tachiai or round 1), ask a gyoji to run the bout manually.
If you're not sure about how manual bouts are run, it's OK to wait and run it later.

It is strongly encouraged to use the slohyo tool to get the right stats for rolls.

Always double check the stats between the gyoji tool / master sheet and the bot before rolling any move

commands are:

Tachiai: !gyoji @discodname1 @discodname2  Tachiai

Rounds: !gyoji @attacker @defender [stance]


If using the gyoji tool:
Enter the opponents
Verify stats against bot
Use the manual bout command (cell M8) for tachiai
Update round number and attacker rikishi
Ask the tachiai winner for a stance

-->