This is the next phase of work once the visuals have been created. 

### 6. **Incorporate edits from review** (RStudio)
Based on the reviewer's comments, you may need to edit your visuals (map or charts). In order to do this, you need to re-knit your vis script. If the reviewer comments are text-based edits, you do not need to re-knit your vis script because the webpage developer will use the tracked changes in the word document to populate the webpage. 

If you need to recreate any of the visuals, you should knit it as HTML [comment out the code: `output_type <- "word"` and 'Knit to HTML']. If you knit it as a .docx, this will save over all of the reviewer's comments. 

Once you've knitted to HTML, you will run the two code chunks below to move the files from GitHub > Y drive and then copy the visuals from Y drive > the website development folder (like in step 5 above).