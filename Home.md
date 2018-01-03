# Welcome

Welcome to the CleanResults documentation! This page should show you how to do just about everything the program is capable of.

# Importing a Competition from the WCA Website

## Download WCA Registration CSV

To import a competition, you first need to download the registration CSV from the WCA website. To do this, go to the "Registration" page of your competition when logged in as a competition official, select all of the competitors, and click "Export as CSV" at the bottom of the page.

## Importing the CSV

In CleanResults, click "Load..." on the left side and navigate to the location of your CSV file, then select it and press "Open". The import process may take a few moments because competitor PBs are being loaded from the WCA Database.

# Data Entry

## Round Selection

To select a round, use the dropdown menu in the lower left and select the round of your choice.

## Competitor Selection

To select the competitor whose results you are entering, you have two options. Ensure that the competitor field (the uppermost box in the data entry grid) is highlighted with lighter blue. Enter either the competitor's CleanResults ID (crid) or start typing their name. When the box turns green, this means you have either typed in a valid crid or you have typed in enough of the name that it can be narrowed down to one person. Backspace or delete will delete the last character you typed.

## Time Entry

To enter a time, you must have a valid competitor selected. After a competitor is selected, press either enter or the down arrow, or click into the first time box. You can then type digits to fill in the time. Periods or any other needed symbols are added in automatically, so you only have to type digits. To enter a DNF, you can type "d" or "/". To enter a DNS, you can type "s" or "*". Backspace or delete will remove your last digit.

To navigate the grid, you can use your arrow keys, the enter key (to go down) or click on any accessible part of the grid to go there. To submit your time, select the "Submit" box and press enter, or click on the "Submit" box when all of the other times are filled in.

Time boxes may be disabled as called for by the event format (such having fewer than five attempts), or because the competitor failed to meet the cutoff. Times cannot be entered into disabled boxes.

If you need to go back to the previous result you entered, you can use the "Return to Previous Result" button in the lower left of the screen. It will not delete or clear the result, but it will bring it back to the screen, where you can re-submit to overwrite the result.

## Voice

To toggle voice, click on the colored circle next to the "Voice" label above the data entry grid. When voice is turned on, you will hear each digit typed spoken aloud, and there is a special sound for pressing delete, moving to the next time, and submitting the time. This allows a data checker to check data without looking up from the scorecard, speeding up the process and eliminating the need for scorecard checking after the competition. 

# Cutoffs and Time Limits

Rounds can be assigned a cutoff or a time limit in the "Round Configuration" section in the lower right. You may enter a cutoff and/or time limit and then check the box next to the appropriate field to set a cutoff, then press "Update Round Information" for the changes to take effect. Invalid cutoffs or time limits are cleared from the box. Cutoffs and time limits are not supported for FMC or Multi-Blind.

These changes are applied retroactively if you have already entered data, so some results could be DNFed or deleted if they didn't meet the new round requirements. However, if your new cutoff or time limit is more lenient, you will need to go back in and re-enter any times that were previously invalid. Cutoffs and time limits should be set as soon as possible. 

# Subsequent Rounds

Subsequent rounds can be added by checking the "Advancing" section in "Round Configuration" and then entering the number of people advancing to the subsequent round, then pressing "Update Round Information". They can be removed by unchecking the box and pressing "Update Round Information". 

## Clearing Rounds

The "Clear Round" button in the lower left will clear all of the results in the round, meaning the competitors are kept but their results are discarded. Any rounds with results in cannot be deleted by unchecking the "advancing" box in the previous round, so they must first be cleared.

# Deleting Competitors

Pressing the colored circle next to the "Entry Mode" or "Delete Mode" will toggle the mode. When you are in delete mode, times cannot be entered. Selecting a competitor and then pressing "Submit" will remove the competitor from the round (but not other rounds). This is useful for deleting the competitors who didn't show up for a round. The "Results Missing" shows the number of unentered competitors, so deleting unentered competitors will ensure that all scorecards were either entered or deleted, and that none are missing.

Competitors can also be deleted from the "Edit Competitors" screen. If you press "Edit Competitors" on the right side, you can press the "Delete" button next to any competitor to remove them from the round.

# Live Results

## Setting Up Live Results
Live results come built-in with CleanResults, but they do need to be set up. This section will be updated as more configuration is added to the program.

## Updating Results

Once some data is entered, clicking "Update Locally" will generate a website on your computer only so that you can preview it. Clicking "View Locally" will take you to the generated website. Note that generating the website may take a few moments.

To update the results online, you first need to update them locally as described above. Then, you can press "Push Online" to push your locally generated website to the internet. In each round, advancing competitors are marked in bold, personal bests are marked with a green outline, and times excluded from averages (for being the fastest or slowest) are marked in parentheses. 

# Competitor Editing

Competitors can be edited using the "Edit Competitors" button. Pressing it will open a list of competitors in the current round, and you can press the "Edit" button next to any competitor to edit their information. Note that birthdates have to be entered in the format yyyy-mm-dd. Once you have updated their information, press "Update" for the changes to take effect. Invalid changes will be reverted to their previous state. The "Close" button will close the window.

To delete a competitor from the round or to clear their results while keeping them in, you can press "Delete" or "Clear" next to the competitor's name.

# Name Checking

Pressing the "Check Names" button will check for any competitors who might not have entered their WCA IDs, and provide you with a list of such competitors and the IDs that they might match with. It will also let you know of any particularly old or young competitors, possibly meaning that a date of birth was incorrectly entered. This process takes a few moments as it needs to connect to the WCA's database in verifying this information.

# Saving and Loading

The "Save" button will save a copy of the results as they are to the folder from which this program was run. You can then open this file with the "Load" button in order to recover from a crash or a major data entry error. Save often! You never know when you might need a backup. These files can also be sent to another computer to continue data entry there.

# Workbook Export

Pressing "Write to Workbook" will export the results to the workbook format used by CubeComps and require by Workbook Assistant. It will create a file called "workbook.xls" in the folder from which you ran this program.

# Feature Requests and Bug Reports

If you have requests for any aspect of the program (the website, the data entry interface, or anything in between), or if you have encountered issues, please contact me at wca@matthewmcmillan.me or @UnsolvedCypher on Telegram. If you would like to use this program at a competition you are organizing or delegating, feel free to let me know so that I can help you in the case that something unexpected happens. Enjoy!