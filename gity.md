# 1. develop tarmog'iga o'tish (yo'q bo'lsa yaratadi)
git checkout develop 2>/dev/null || git checkout -b develop

# 2. Nima o'zgarganini ko'rish
git status

# 3. Commit'lar — tartib muhim: "rice" commit'i ex05.md dan OLDIN bo'lishi kerak
git add src/ex01.md && git commit -m "ex01: record or problem"
git add src/ex02.md && git commit -m "ex02: cohort report"
git add src/ex03.md && git commit -m "ex03: why newcomers leave"
git add src/rice.csv src/ex04.md && git commit -m "rice"
git add src/ex05.md src/wireframe.html && git commit -m "ex05: solution and wireframe"
git add src/problem_decomposition.md && git commit -m "ex06: problem decomposition"
git add src/prototype/index.html src/prototype/lichess.png src/prototype/prototype.png src/ex07.md && git commit -m "ex07: bonus prototype"

# 4. Tekshirish: rice, ex05 dan pastda (oldinroq) turishi kerak
git log --oneline

# 5. GitLab'ga yuborish
git push -u origin develop
