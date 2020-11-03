# Kuidas alustada?
Selleks, et alustada projekti nii, et see oleks kohe alguses Githubis, siis soovitan teha nii:

1. Logi Githubi sisse
1. Vajuta Repositories nuppu
1. Vajuta rohelist New nuppu
1. Pane repositooriumile nimi (Repository name)
1. Vali Private või Public
1. Pane linnuke Add a README file ette
1. Pane linnuke Add .gitignore ette
1. Vali .gitignore template: Node
1. Vajuta Create Repository nuppu
1. Avanenud lehel vajuta rohelist Code nuppu ja kopeeri sealt repositooriumi link (näit: https://github.com/mrttlu/test.git)
1. Mine oma arvutis terminalis (command promptis) kausta, kuhu soovid projekti kausta tekitada
1. Kirjuta: git clone repositooriumi link (git clone https://github.com/mrttlu/test.git) ja vajuta enter klahvi
1. Võid loodud kausta hakata koodi kirjutama
* Kirjutatud koodi githubi laadimine:

  * terminalis (command promptis) kirjuta:
  * git add .
  * git commit -m 'Kirjeldus selle kohta, mida vahepeal teinud oled vms'
  * git push
* .gitignore fail - fail, milles kirjeldatakse failid ja kaustad, mida ei soovita üles laadida koodihalduskeskkonda

  * Node projektide puhul ei ole vaja üles laadida node_modules kausta, kuna see on tihti üsna suuremahuline ja seda on lihtne uuesti taasluua (npm install)
  * Githubi poolt loodud node .gitignore faili näidis: https://github.com/mrttlu/esimene/blob/main/.gitignore
* Career Karma .gitignore Files: A Guide for Beginners: https://careerkarma.com/blog/gitignore/

* Giti kasutamise mured
  * Kuidas oma olemasolev projekt git-i üles laadida - https://docs.github.com/en/free-pro-team@latest/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line
  * Git cheat sheet - https://education.github.com/git-cheat-sheet-education.pdf
  * Traversy Media 33 minutit pikk video sellest, mis on git ja kuidas sellega alustada jms. - https://www.youtube.com/watch?v=SWYqp7iY_Tc
  * Teiste ja oma projekti saab oma arvutisse kloonida käsuga: git clone repositooriumi link (näiteks git clone https://github.com/mrttlu/esimene.git)
  * Giti repositooriumi lingi saab rohelise Code nupu alt:
  ![Giti repositooriumi link](https://github.com/mrttlu/esimene/blob/main/docs/images/gitAadress.png)
  * Peale kloonimist pead kindlasti minema kloonitud repositooriumi kausta (näiteks cd esimene)
  * Kui oled repo alla klooninud, siis enne kui selle käivitada saad, tuleb sõltuvused alla laadida käsuga npm install (seda tuleb teha selles kaustas, kus on fail package.json)