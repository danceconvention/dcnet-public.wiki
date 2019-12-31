# Contest Scoring

This document contains important information about competitions runtime processes and scoring procedures. 

## Pre-Requisites
### Data Consistency
* All competitors supposed to enter competitions **must** have their registrations in a state allowing contest entrance (APPROVED or PAID). Use **Stats/Search** interface to detect any signups in **UNCONFIRMED** or **REGISTERED** state and fix them **before** competition.
* For Strictly/Routine divisions all couples **must** be consistent (that is, contest registrations should be properly linked to each other). Use **Competitors/Couples** interface to check for inconsistent couples and fix them **before** competition.

### Setup
* Stable Internet connection (not necessarily a fast one, regular 3G is sufficient) is a basic infrastructure requirement.
* It is **recommended** to have scoresperson desk in the ballroom so he/she remains in direct contact with the head judge and able to monitor the competition process closely.
* Scoresperson desk **must** have proper lighting (to quickly read score sheets if you are using paper input).
* Fast printer with enough paper and supplementary toner cartridge **must** be configured before competition starts.
* Backup Internet connection **must** be configured before competitions to easily switch connection when/if primary network connection fails.

## Workflow
In general, you **should** observe the following procedure.
* Start contest check-in and perform the check-in. You may use mobile devices and electronic check-in (recommended), or print out check-in sheets and check competitors in manually. **Make sure to have a consistent competition check-in process**. Proper check-in ensures that everything runs smoothly later.
* After check-in is completed, print out MC Announce and Judging Sheets for prelims round (if you are using Instant Scoring, prepare devices accordingly). Those who have missed check-in **should not** be permitted to dance (this decision is left to promoter's discretion, but adding dancers to already running preliminary round significantly complicates scores input).
* Call out dancers in the order given by MC Announce Sheet. If genders are uneven and you have for example to add leaders from the first heat to the last one, judges **should not** append them to the end of scoring sheets with a different score marks. 
* After the round is finished, enter scores and calculate callbacks (for prelims) or placements (for finals).
* If there are any ties, consult Head Judge about tie resolution.
* After everything is resolved, print out Callbacks Sheet, finish current round and proceed to the next one, starting with printing MC announce and judging sheets. For the final round, print out relative placement scores and verify them with Head Judge.
* If you need to add dancers from the previous round to the next round manually, you may use **Add alternate** dropdown box.
* If you need to remove dancers from the current round, you may use **Scratch** in prelimiary rounds or **Remove** in the final rounds - those operations are available if you open the drop-down menu by clicking a bib number.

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

Most likely, when scoring preliminary rounds, you are going to have ties. This is normal, especially when the panel is not fully agree on several aspects/criteria.

**Tie** in preliminary round means that normalized scores (shown on the right of scores form) matches either:
* For couples/dancers automatically assigned CALLBACK status (green) and ALT status (blue).
* For couples/dancers automatically assigned ALT status (blue) and NO status (blue/orange)
* Both of the above.

General strategy here is to find at least one **natural break**. Natural break occurs between two dancers/couples with **different** normalized scores. 

Once you found the natural break, you may set up callback/alternate overrides (for Jack & Jill competitions it can be set separately for leaders and followers).

### Manual callbacks

In some circumstances you may want to mark competitors for callbacks  manually. You can do that using callback option in the bib drop-down menu. Manual callbacks must be set **before** the round is finished. Please note that setting manual callback also automatically resolves the tie in preliminary round. So if you have multiple ties in the last callback entries, you might want to mark all of those you need to call back as "manual callback" so it's going to be seen on printouts. This way you'll have less questions from competitors which were not called back while having the same score in preliminary round (this is not an unusual situation).

### Using head judge scores directly

This **not** a recommended (and not allowed for WSDC registry divisions). You may directly include head judge scores in the tally and re-calculate results if you don't have any other choice.