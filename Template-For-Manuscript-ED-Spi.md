Here a proposition for the new manuscript template.

It's separate in 4 files:

- Preambule: list of package required

- Funct_TemplateECN: program for the implementation

- Input_TemplateECN: Programm for addinformations and completed the template with personalinformations

- Main Manuscrit: minimal program for validation of the template

Some particularity:

- be careful with picture repertory (you will maybe need to change de directory if you change the files organisation),

Example extract from Funct_TemplateECN:

'pgfdeclareimage[width = 0.17paperwidth]{logocn}{../TemplateFiles/logocn-rvb} % Logo ECN-rvb'

- 1 or 2 co-director names are possible, (auto-modification of the title "Co-encadrants de These")

- 0, 1 or 2 invite names are possible, (auto-modification of the title "Invité" or suppression if not used)

Exemple of input line (Input_TemplateECN)

'MyTitle{"Titre de Thèse"}'

'direcThese{Prénom Nom}{Fonction et établissement}'

You will need simply to change the informations.

It's a progress version, but normally it's working find!

Some issues are possible if name/function of jury member, director, ... are too long (not enough place)

All files are here: [Files](https://box.ec-nantes.fr/index.php/s/3QIds7Rv0L5f37j)
