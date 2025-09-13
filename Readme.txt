cd ~/Desktop
mkdir BUGAHOD_IT120_Act1
cd BUGAHOD_IT120_Act1
touch Profile.txt Education.txt Background.txt Readme.txt Test.py
nano Profile.txt
nano Education.txt
nano Background.txt
nano Readme.txt
nano Test.py

git init
git branch -M main
git add .
git commit -m "Initial commit with basic files"

git checkout -b BUGAHOD_B1
nano Profile.txt
git add Profile.txt
git commit -m "Added extra profile info in BUGAHOD_B1 branch"
git checkout main

git checkout -b BUGAHOD_B2
nano Education.txt
git add Education.txt
git commit -m "Added college info in BUGAHOD_B2 branch"
git checkout main

git checkout -b BUGAHOD_B3
nano Background.txt
git rm Test.py
git commit -am "Added contact info and removed Test.py in BUGAHOD_B3 branch"
git commit -am "Added contact info and removed Test.py in BUGAHOD_B3 branch"   # (no changes, clean)
git checkout main

git checkout -b BUGAHOD_B4
nano Readme.txt
git rm Test.py
git commit -m "Added git commands to Readme.txt and removed Test.py in BUGAHOD_B4 branch"
