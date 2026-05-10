# Git_Assignement_HV_10May2025
# Question 1:  Project Initialization & First Push Objective
**Steps Taken:**
a. Checking repository initialization
   git init
b. File created named app.py and added some Python code
   print("Assignment question 1")
c. Checking the current Git status
   git status
d. Stage the file
   git add app.py
e. Again Checking the current Git status
   git status
f. Commit with a meaningful message
   git commit -m "Initial Commit for Question 1"
g. Pushing code to repository
   git push
   **Screen Shot**
   <img width="1112" height="827" alt="image" src="https://github.com/user-attachments/assets/6af9e9f5-dd12-429f-8eea-3db1ce3d596b" />

# Question 2: Working with Changes & History Objective
**Steps Taken:**
a. Modifying app.py with
   print("Assignment question 2")
b. Checking current status
   git status
c. View differences in the file
   git diff
d. Stage only specific changes
   git add -p app.py
e. Stage only specific changes
   git add -p app.py
f. Commit with a clear message
   git commit -m "Added print function for Question 2"
g. Make Another Change in app.py
   print("Another change in question 2")
h. Stage all changes
   git add .
i. Commit again
   git commit -m "Added another print function for Question 2"
j. View full commit history
   git log
i. View compact (one-line) history
   git log --oneline
**Screen Shot**
<img width="1268" height="907" alt="image" src="https://github.com/user-attachments/assets/df042739-af70-4326-b612-0c3c80276062" />

# Question 3: Branching & Feature Development Objective
**Steps Taken:**
a. Create a new branch (e.g., feature-update)
   git branch (Checking active branch i.e main)
   git branch feature-update
b. Switch to the new branch
   git checkout feature-update
c. Modify app.py with new feature logic
   print("Modified version for question 3")
d. Stage and commit the changes
   git status (Checking changes)
   git add app.py (Stage changes)
   git commit -m "Modify file for question 3" (Commit Changes)
e. Switch Back to Main Branch
   git checkout main
f. Merge Feature Branch into Main
   git merge feature-update
g. Verify changes are merged
   git log --oneline (Check commit history)
   cat app.py (Verify file content)
h. Delete the branch safely
   git branch -d feature-update
i. Try force deleting a branch (create a dummy branch for this)
   git checkout -b dummy-branch (dummy branch)
   print("Dummy branch testing") (Added temporary changed in app.py)
   git add .
   git commit -m "Dummy branch commit" (Commit dummy changes)
   git checkout main (Switch back to main)
   git branch -D dummy-branch (Force delete branch)
**Screen Shot**
<img width="1322" height="911" alt="image" src="https://github.com/user-attachments/assets/2aba9b90-5ea0-4d7f-960c-b413d00eea27" />
<img width="1365" height="737" alt="image" src="https://github.com/user-attachments/assets/aeee8d4e-7086-45d5-9158-ed1b0f43c85a" />



   
