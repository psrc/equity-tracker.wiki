This is the next phase of work once all of the steps in the data generation and visualization instructions have been completed. The information in this page applies to both the analyst creating the material and the reviewer(s). 

### 6. **Update the excel spreadsheet** (Teams)
Once the various outputs and scripts have been saved/moved to the correct locations (see Step 5.5 in [Data Generation and Visualization](https://github.com/psrc/equity-tracker/wiki/Data-Generation-and-Visualization)), you can update the last tab (_Production & Review_) in the spreadsheet on Teams (Equity Tracker > General > Files > Indicator Selection Process > IndicatorResearch_08222023). This will let others know that your materials are ready to be reviewed and edited. You may also want to let people know that your indicator is ready for review. 

### 7. **Data Review** (Word)
The first round of review will be conducted by someone familiar with data on the Equity Tracker project team. The goal of this first round of review is to read through the drafted 'data call outs' and 'insights & analysis' sections to make sure the information is reasonable and clear enough (are the values rounded correctly? do the call outs and insights reflect what is shown in the visuals? etc.)

**For data reviewers** 
1. Let the equity tracker project team know that you are reviewing the specific indicator so that you are the only one to open the word document 
2. Open the .docx file in the Y drive (Y:\Equity Indicators\X-theme\X##-indicator-name\X##-indicator-name.docx). You can also open the .html file (same location) to be able to interact with the map and charts since the visuals in .docx file are static
3. Save and rename the .docx as **X##-indicator-name-reviewed.docx** (adding **-reviewed** after the indicator name) - this prevents potential overwriting when the 'vis' script is re-knitted with edits later on in the process
4. Set to 'Track Changes' - there are multiple ways to do this in Word (like, _Review in the ribbon tab > Track Changes > For Everyone_ or _Reviewing drop down menu_) 
5. Start reading through the document, making changes or comments as needed. If something is unclear flag it for the analyst
6. Once you are finished, update the Teams spreadsheet (last tab: Production & Review) by adding an 'X' in the 'Review Complete' column (J) 

Although you have completed the first round of reivew, stay tuned! The analyst may need to ask you to clarify one of your commments or may want to work with you to workshop phrasing or a concept

### 8. **Incorporate edits from review** (RStudio)
This part of the review process will be a chance for analysts to review and respond to any of the comments made by the reviewer(s). They may need to ask the reviewer(s) a quesion or discuss comments or suggestions that the reviewer(s) made. 

**For analysts** 

Once your material has been reviewed, you should review the track changes and comments in the .docx file (Y:\Equity Indicators\X-theme\X##-indicator-name\X##-indicator-name-reviewed.docx).

#### If there are edits to the visuals
Based on the reviewer's comments, you may need to edit your visuals (map and/or charts). After making the necessary updates to the code, you need to re-knit your vis script as HTML [comment out the code: `output_type <- "word"` and 'Knit to HTML']. 

Once you've knitted to HTML, you will run the two code chunks below to move the files from GitHub > Y drive and then copy the visuals from Y drive > the website development folder (like in step 5 of the [Data Generation and Visualization](https://github.com/psrc/equity-tracker/wiki/Data-Generation-and-Visualization) instructions).

#### If there are edits to the text
If the reviewer comments are text-based edits, you do not need to re-knit your vis script because the webpage developer will use the tracked changes in the word document to populate the webpage. Make sure the final version of the values/phrasing is clear so that the webpage developer can easily interpret what to include on the indicator webpages. 