# Contest Scoring

This document contains important information about competitions runtime processes and scoring procedures. 

## Pre-Requisites
### Data Consistency
* All competitors supposed to enter competitions **MUST** have their registrations in a state allowing contest entrance (APPROVED or PAID). Use **Stats/Search** interface to detect any signups in **UNCONFIRMED** or **REGISTERED** state and fix them **BEFORE** competition.
* For Strictly/Routine divisions all couples **MUST** be consistent (that is, contest registrations should be properly linked to each other). Use **Competitors/Couples** interface to check for inconsistent couples and fix them **BEFORE** competition.

### Setup
* It is **RECOMMENDED** to have scoresperson desk in the ballroom so he/she remains in direct contact with the head judge and able to monitor the competition process closely.
* Scoresperson desk **MUST** have proper lighting (to quickly read score sheets).
* Fast printer with enough paper and supplementary toner cartridge **MUST** be configured before competition starts.
* Backup Internet connection **MUST** be configured before competitions to easily switch connection when/if primary network connection fails.

## Workflow
In general, you **SHOULD** observe the following procedure.
* Start contest check-in and perform the check-in. You may use mobile phones and QR code scan (recommended), or print out check-in sheets and check competitors in manually. **DON'T TRY TO SAVE TIME ON CHECK-INS**. Proper check-in ensures that everything runs smoothly later.
* After check-in is completed, print out MC Announce and Judging Sheets for prelims round. Those who have missed check-in **SHOULD NOT** be permitted to dance (this decision is left to promoter's discretion, but adding dancers to already running preliminary round significantly complicates scores input).
* Call out dancers in the order given by MC Announce Sheet. If genders are uneven and you have for example to add leaders from the first heat to the last one, you **SHOULD NOT** allow judges to append them to the end of scoring sheets with a different score marks. 
* After the round is finished, enter scores and calculate callbacks (for prelims) or placements (for finals).
* If there are any ties, consult Head Judge about ties resolution.
* After everything is resolved, print out Callbacks Sheet, finish current round and proceed to the next one, starting with printing MC announce and judging sheets. For the final round, print out relative placement scores and verify them with Head Judge.
* If you need to add dancers from the previous round to the next round manually (for example when one of callbacks didn't show up) you can do that by pressing "arrow" buttons on the right. But those buttons are disabled until you finish previous round (**Finish Round** button).
* If you need to remove dancers from the current round, you can do that using **Edit Competitors** button before scoring.

## Entering Scores

### Preliminary rounds

* For prelims, 1 stands for YES, 2 stands for ALT and 3 stand for NO. If the field is skipped using TAB key, it's automatically populated with NO. For ALT scores you may enter rankings - 2.1 stands for ALT1, 2.2 for ALT2 and so on.
* You can use TAB key to navigate through columns. Skipping a cell with a TAB key automatically sets this cell to 3 (NO).
* When you enter the scores, you have a floating window on the right side that shows current judge score stats.
* After entering all scores press Save, then press Calculate.
* For separated scoring for each gender (JnJ prelims, ProAm contests) you need to repeat this for both Leaders and Followers
* If competitor didn't show up, you can mark him/her as **Scratch**; scratched entries are removed when you finish the round after entering scores; this option is available from the drop-down menu on the bib number

### Final rounds

* Enter scores from each judge (info panel on the right will detect consistency errors instantly)
* Press Calculate once you are done
* If you encounter tied scores, re-calculate with TTB (Total Tie Break) enabled
* If TTB doesn't help to resolve ties, consult head judge; adding head judge scores to resolve ties should be used as a last resort

## Adjusting Preliminary Rounds

Most likely, when scoring preliminary rounds, you are going to have ties. This is normal, especially when panel is not fully agree on several aspects/criteria.

**Tie** in preliminary round means that normalized scores (shown on the right of scores form) matches either:
* For couples/dancers automatically assigned CALLBACK status (green) and ALT status (blue).
* For couples/dancers automatically assigned ALT status (blue) and NO status (black/white)
* Both of the above.

General strategy here is to find at least one **natural break**. Natural break occurs between two dancers/couples with **different** normalized scores. 

Tie example (initial setup is **8 callbacks** and **2 alternates**): ![Tie Example](http://monosnap.com/image/7qbkjY94EK1FHsjo9gx7LbhCcHPuR3.png)

Ties occur between #8 and #9-10 (normalized score 6.24). Natural breaks occur between #7 and #8, then between #10 and #11, then between #13 and #14. Your choices there:
* 7 callbacks with no alternates
* 7 callbacks with 3 alternates
* 10 callbacks with no alternates
* 10 callbacks with 3 alternates

You set callbacks/alternates overrides via callbacks/alternates override control: ![Callback/Alt override](http://monosnap.com/image/nqHKMy7iaFPBuDjVTSl6hSzEBJ1xxb.png)

After setting this to 7/0 you have your ties resolved.

This algorithm might be tricky when in Jack-N-Jills you have natural breaks for Leaders and Followers at different positions (which is very likely to happen for huge divisions like Novice Jack-N-Jill). In this case, you **MAY** leave ties for either Leaders or Followers unresolved. Tie between Alternates and Non-Callbacks is generally more acceptable than a tie between Callbacks and Alternates.

Another option you have at your disposal is including Head Judge scores into consideration (there's a separate toggle **Consider Head Judge Scores**). By default, Head Judge scores are not included (unless Head Judge is explicitly specified on the lineup for a particular round, which is **NOT RECOMMENDED**). **NOTE**: if you use this option, Head Judge scores will be included for **ALL** competitors (not just tied ones). If that's undesirable, you need to use Manual Callback instead (see below).

### Manual callbacks

In some circumstances you may want to mark competitors for callbacks  manually. You can do that using callback option in the bib drop-down menu. Manual callbacks must be set **before** the round is finished. Please note that setting manual callback also automatically resolves the tie in preliminary round. So if you have multiple ties in the last callback entries, you might want to mark all of those you need to call back as "manual callback" so it's going to be seen on printouts. This way you'll have less questions from competitors which were not called back while having the same score in preliminary round (this is not an unusual situation).

