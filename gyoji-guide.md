# Pre Basho

## [Readying](#readying)

* Did Rikishi win **[\#Special Prizes](Guide-Main#special-prizes)** last Basho?

  * 1 Special Prize = +1 Training Point

  * 2 Special Prizes = above + 1 Recovery Die (if not already owned)

  * 3 Special Prizes = above + 10 Focus Points

* Yusho or Jun Yusho?

  * Makuuchi Yusho = +2 Training Points (stacks with other bonuses)

  * Makuuchi Jun Yusho = +1 Training Point (stacks with other bonuses)

  * Juryo/Makushita Yusho = +1 Training Point (stacks with other bonuses)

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

* Check Heya Bonus

* **[Oyakata Bonus](Guide-Main#oyakata-bonus)**?

  * Makuuchi = +8 Focus Points

  * Juryo = +2 Momentum (stacks with other Momentum)

  * Makushita = +1 Training Point

* **[\#Momentum](Guide-Main#momentum)**?

* TP Threshold?



| Total TP Spent | Cost to Raise Attribute |
| --- | --- |
| 0-12 | 1 |
| 13-36 | 2 |
| 37+ | 3 |



The columns **MUST** be split between each threshold for the sheet to calculate correctly!

# During the Basho

## [Match Logging](#match-logging)

* Did link jump to correct Rikishi cell?


**Codes**

* **Y1-Y4, N1-N4, K1-K4, T1-T4, O1-O4** = Kimarite Codes

* **\[kimariteCode\]x** = win by Spec variant, e.g. K1a

* **CRIT** = win by Crit Tachiai

* **R** = win by Reversal / gyoji gunbai sashichigae

* **F** = Fusen win/Fusensho

* **L** = Loss by kimarite or Fusen loss/Fusenpai

------------------------------------------------------------------------

## [\#Base Die Drop](#base-die-drop)

* Check Rikishi stats against bot

* Touch purple. Deduct Base Fatigue value from *previous basho* by 10, add Note with the changes.

* Add +1 to **Base Level Reduction** cell

* Ask another Gyoji to double-check

------------------------------------------------------------------------

## [Slohyo](#slohyo)

* Check version of Gyoji Tool in *\#gyoji-quick-links*

* Are the Slohyo responses valid? Tachiai links properly into chosen Kimarite?

* Do Rikishi stats in Master Sheet and Bot match?

* Double-check Focus Points, Injury Threshold, Fatigue (Matta Gremlins strike again?)


Run Slohyo

* Matta? (difference of 0-2)

* CRIT Tachiai? (difference of 50+)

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

## Prizes and Yusho


**Yusho**

* **Y** = Makuuchi Yusho

* **JY** = Makuuchi Jun Yusho

* **JC** = Juryo Yusho

* **MsC** = Makushita Yusho

* **SdC** = Sandanme Yusho

**Prizes**

* **O** = Outstanding Performance / Shukunsho

* **F** = Fighting Spirit / Kantosho

* **T** = Technique / Ginosho

* **Shimpan's Recognition** does not have a code and must be added to Focus Points manually.

## Kensho

* +100 Kensho per solo commentated bout

* +50 Kensho per duo/multi-commentated bout

* Additional amount decided by the Big Boss

## Mochikyukin

* Leave it to the Big Boss

## [Training Rolls](#training-rolls)


**4d40 t(X) + 3 + (Bonuses)**


X = training roll threshold based on \# of basho completed (for more details, see: **[Guide:Main#Training Rolls](Guide-Main#training-rolls)**)

| Training Roll Threshold |  |
| --- | --- |
| Basho Completed | Threshold Value (X) |  |
| 0-1 | 10 |
| 2-3 | 11 |
| 4-5 | 13 |
| 6-7 | 15 |
| 8-10 | 18 |
| 11-13 | 21 |
| 14-16 | 25 |
| 17-19 | 30 |
| 20+ | 36 |



| Training Roll Bonuses (cumulative) |  |
| --- | --- |
| Bonus | Condition |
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

* check against <https://docs.google.com/spreadsheets/d/1s-2Q3GscBfwP0kXQ1NukKDsEsJFbBGDFGZH_S-gSpt8/edit?usp=sharing>


| Training Roll Perks |  |
| --- | --- |
| Perk Code |Description |Requirement to purchase |  |
| T1a | -1 t on each training roll | Sekiwake x2 |
| T1b | -1 t bonus when earning a prize | Komusubi x2 |
| T1c | -1 t on KK, +1t on 7-8, +2 t on 6-9 or worse | Maegashira x5 |
| T2a | add +ir3 to training rolls | Ozeki |
| T2b | add +r3 (not +ir3) to training rolls | Komusubi x5 |
| T2c | 2 TP floor until you reach b25 | Maegashira x5 |
| T2d | 3 TP protection extends until you reach b22 | Juryo x3 |


everyone else

* **4d40 t(X) + 3**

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

------------------------------------------------------------------------

# [Perks](#perks)

|  Group  |  Description  |  Code  |  Cost  |  Effect  |  Requirement / Notes  |
|  ---  |  ---  |  :---:  |  ---:  |  ---  |  ---  |
|  Stat Bonus  |  Offers a bonus to the initial base stats which do not count against TP calculation costs.  Only one of these perks can be purchased per rikishi and points can be distributed in any legal combination.  |  S1a  |  4000  |  Stat Bonus +1 (applied in 1st Basho)  |  -  |
|     |    |  S1b  |  7200  |  Stat Bonus +2 (applied in 1st Basho)  |  -  |
|     |    |  S1c  |  13000  |  Stat Bonus +3 (2 applied in 1st Basho, 1 applied in 2nd Basho)  |  costs 2 perk slots  |
|     |    |  S1d  |  23500  |  Stat Bonus +4 (2 applied in 1st Basho, 1 applied in 2nd and 3rd Basho)  |  costs 2 perk slots  |
|     |    |    |    |    |    |
|  Training Roll Modifiers 1  |  Offers a bonus to all training rolls  |  T1a  |  44000  |  -1 t on each training roll  |    |
|    |    |  T1b  |  15000  |  -1 t bonus when earning a prize  |    |
|    |    |  T1c  |  8500  |  -1t on KK, +1t on 7-8, +2 t on 6-9 or worse  |    |
|    |    |    |    |    |    |
|  Training Roll Modifiers 2  |  Offers a bonus to all training rolls  |  T2a  |  52500  |  add +ir3 to training rolls  |    |
|    |    |  T2b  |  16000  |  add +r3 (not +ir3) to training rolls  |    |
|    |    |  T2c  |  12500  |  4 TP floor until you reach base 25  |    |
|    |    |  T2d  |  5000  |  5 TP protection extends while you are base 21  |    |
|    |    |    |    |    |    |
|  Fatigue  |  Offers various fatigue bonuses which can be purchased once per rikishi.  |  F1a  |  4000  |  No basho fatigue if injured during basho  |    |
|    |    |  F1b  |  12500  |  Gain round fatigue one round later.  |    |
|    |    |  F1c  |  25000  |  Fatigue die costs only 6% fatigue.  |    |
|    |    |    |    |    |    |
|  Momentum  |  Offers various momentum bonuses which can be purchased once per rikishi.  |  M1a  |  7000  |  ichimon bonus +1  |    |
|    |    |  M1b  |  7000  |  prize or JY +1 in Makuuchi  |    |
|    |    |  M1c  |  20000  |  momentum gain +1 at Sanyaku  |    |
|    |    |    |    |    |    |
|  Focus  |  Offers various focus die related bonuses.  |  F2a  |  7000  |  five free focus points to start each basho  |    |
|    |    |  F2b  |  35000  |  focus dice cost does not increase for Yokozuna or Ozeki  |    |
|    |    |  F2c  |  5000  |  focus dice cost only 3 FP in Juryo and below  |    |
|    |    |  F2d  |  15000  |  focus dice cost does not increase for Ozeki  |    |
|    |    |    |    |    |    |
|  Sansho  |  -  |  P1  |  8500  |  On promotion to Juryo they get a 4d40 t20 training roll. Floor of 1  |    |
|    |    |  P2  |  8500  |  Each time they reach a career high rank, they earn a FD  |    |
|    |    |  P3  |  8500  |  On achieveing base 23 they earn a recovery die  |    |
|    |    |    |    |    |    |
|  Threshold  |  Threshold modifications.  |  I1a  |  75000  |  Threshold is 3 higher than usual  |    |
|    |    |  I1b  |  35000  |  Threshold is 2 higher than usual  |    |
|    |    |  I1c  |  10000  |  Threshold is 1 higher than usual  |    |
|    |    |    |    |    |    |
|  Achievements  |  -  |  A1  |  10000  |  Resting restores 45% fatigue instead of 40%  |    |
|    |    |  A2  |  8500  |  Additional 1 momentum at career high rank. repeat rank does not count  |    |
|    |    |  A3  |  8500  |  Once per base die, you may ignore an injury.  |    |
|    |    |    |    |    |    |
|  Makushita Tsukidashi  |  Prestiged Rikishi starts career in Mid-Makushita. To be bought in conjunction with S1c/d  |  M2  |  15000  |  Full stats can be applied in first basho  |    |
|    |    |    |    |    |    |
|    |    |    |    |    |    |
|  Kabu  |  A retired Player can begin their own heya  |  K1  |  42000  |    |    |