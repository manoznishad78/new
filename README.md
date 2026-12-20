program 5
mkdir p5
cd p5
git --version
git init
git config user.name "manoznishad78"
git config user.email "manoznishad78@gmail.com"
echo "This is master branch" > file1.txt
git add .
git commit -m "Initial commit on master"
cd ..
git init --bare remote.git
cd p5
git remote add origin ../remote.git
git push -u origin master
cd ..
git clone remote.git p5-other
cd p5-other
git config user.name "Other User"
git config user.email "amitnishad5690@gmail.com"
echo "Remote change by other user" > remote.txt
git add .
git commit -m "Remote update"
git push origin master
cd ../p5
echo "Local change" > local.txt
git add .
git commit -m "Local update"
git fetch origin
git rebase origin/master
git checkout -b feature-branch
echo "Feature work" > feature.txt
git add .
git commit -m "Added feature"
git checkout master
git merge feature-branch --no-ff -m "Merged feature-branch into master"
git log --oneline --graph --all
git push origin master

program 7
mkdir p7
cd p7
git init
echo "Hello Git Tag" > file.txt
git add file.txt
git commit -m "Initial commit"
git tag v1.0
git tag
git log --oneline --decorate
git show v1.0

program 6
cd ~
mkdir p6
cd p6
git init -b main
echo "Hello git pull program" > text.txt
git add .
git commit -m "first commit"
git remote add origin https://github.com/manoznishad78/Program6.git
git remote -v
git push -u origin main
git checkout main
git pull origin main
cat text.txt
git log --oneline

program 8 
mkdir p8
cd p8
git init
git config user.name "Your Name"
git config user.email "your@email.com"

echo "Initial file" > file.txt
git add .
git commit -m "Initial commit"

git checkout -b source-branch

echo "Commit 1 from source" >> file.txt
git add .
git commit -m "Source Commit 1"

echo "Commit 2 from source" >> file.txt
git add .
git commit -m "Source Commit 2"

echo "Commit 3 from source" >> file.txt
git add .
git commit -m "Source Commit 3"

git log --oneline

program 9
mkdir Program9
cd Program9
git init
git config user.name "Your Name"
git config user.email "your@email.com"

echo "Hello Git" > file1.txt
git add .
git commit -m "First commit: Added file1.txt"

echo "Learning Git History" >> file1.txt
git add .
git commit -m "Second commit: Updated file1.txt"
git log --oneline

->output
a1b2c3d (HEAD -> master) Second commit: Updated file1.txt
e4f5g6h First commit: Added file1.txt

again
git show a1b2c3d

git log -n 1 a1b2c3d

program 10
mkdir p10
cd p10
git init
git config user.name "amit667"
git config user.email "amit667@gmail.com"

echo "Initial commit" > file1.txt
git add .
GIT_AUTHOR_DATE="2024-02-10T10:00:00" GIT_COMMITTER_DATE="2024-02-10T10:00:00" git commit -m "Added first commit"

echo "Second commit" >> file1.txt
git add .
GIT_AUTHOR_DATE="2024-06-15T11:30:00" GIT_COMMITTER_DATE="2024-06-15T11:30:00" git commit -m "Update Second commit"

echo "Third commit" >> file1.txt
git add .
GIT_AUTHOR_DATE="2024-11-20T14:00:00" GIT_COMMITTER_DATE="2024-11-20T14:00:00" git commit -m "Final Third commit"


git log --author="amit667" --since="2024-01-01" --until="2024-12-31"
