## Description

The plugin suite offers two important features:
* Logical connection between questions and teaching modules (adaptive)
* Access restriction to the modules based on the results obtained from a test input (ad)

## Adaptive

This procedure allows you to associate one or more questions to one or more teaching modules.
1. Log in as an administrator in your Moodle installation
2. Click on "Site administration > Plugin > Local plugin > Adaptive"
3. You will be redirected to the Adaptive plugin home page

Three sections are accessible from here:
* Tags Manager
* Assets
* tagQuestions

Each of these sections will be described below.

### Tags Manager

This section allows you to create, modify or delete a tag. A tag is a string representing the content of the Moodle's resource/activity.

#### Create a tag  
1. Enter the name of the new tag in the "Name" field
2. Enter a description for the new tag in the "Description" field
3. Click "Add"
4. The system will notify you of successful entry
5. Click on "Back"

#### Modify a tag
1. Select the tag you want to modify from the “Existing Tags” list
2. Enter the new tag name in the "New Name" field
3. Enter the new description of the tag in the "New Description" field
4. Click "Edit"
5. The system will notify the change
6. Click on "Back"

#### Delete a tag
1. Select the tag you want to delete from the “Existing Tags” list
2. Click on "Delete"
3. The system will notify the successful elimination
4. Click on "Back"

### Assets
This section allows you to assign one or more tags to each existing resource and delete an existing connection between a resource and one or more tags. An Asset is a Moodle’s resource or activity with one or more tags.

#### Create an asset
1. Select the resource to be associated with a tag from the "Resources" list in the "Add Asset" section
2. Select the tag to be associated with the selected resource from the “Available Tags” list in the “Add Asset” section
3. Click "Add"
4. The system will notify the successful creation of the connection
5. Click on "Back"

#### Delete an asset
1. Select the resource for which to display the associated tags from the "Resources" list in the "Existing Assets" section
2. Select the tag for which to delete the association with the selected resource from the "Linked Tags" list in the "Existing Assets" section
3. Click on "Delete"
4. The system will notify the cancellation of the connection
5. Click on "Back"

### tagQuestions
This section allows you to create a connection between each question in the question repository and one or more available resources and delete an existing connection between a question and one or more resources. A tagQuestions is a set composed by the text of the question, one or more correct answer, one or more wrong answer, one or more reference to an asset and a rate.
In the following examples we consider that you have already created a set of questions. 

#### Create a tagQuestion
1. Select the question to which you want to associate one or more resources from the "Question" list in the "Add tagQuestion" section
2. Select the resource you want to associate from the “Available Resources” list in the “Add tagQuestion” section
3. Click "Add"
4. The system will notify the successful creation of the connection
5. Click on "Back"

#### Delete a tagQuestion
1. Select the question for which to view the associated resources from the "Question" list in the "Existing tagQuestions" section
2. Select the resource for which to delete the connection with the selected question from the "Available Resources" list in the "Existing tagQuestions" section
3. Click on "Delete"
4. The system will notify the successful creation of the connection
5. Click on "Back"

## AD

2.2  Funzionalità plugin “ad”

Questo plugin permette di settare come “condizione per l’accesso” la condizione “adaptive”.
Questa può essere impostata al momento della creazione di una risorsa o successivamente modificandone una.
Per entrambe le procedure descritte qui di seguito è necessario effettuare il login nel sito con un account con privilegi amministrativi.

Impostazione del criterio adaptive al momento della creazione di una risorsa
1.	Cliccare su “Aggiungi criterio” nella sezione “Condizioni per l’accesso”
2.	Selezionare “Adaptive”
3.	Dal menù a tendina selezionare “Adaptive Restriction”
4.	Selezionare poi “Salva e torna al corso” o “Salva e visualizza”

Impostazione del criterio adaptive 
1.	Cliccare sul corso desiderato
2.	Cliccare su “Abilita Modifica”
3.	Scegliere la risorsa per la quale inserire il criterio “adaptive” come criterio di accesso e cliccare su “modifica”
4.	Cliccare su “Impostazioni”
5.	Cliccare su “Aggiungi criterio” nella sezione “Condizioni per l’accesso”
6.	Selezionare “Adaptive”
7.	Dal menù a tendina selezionare “Adaptive Restriction”
8.	Selezionare poi “Salva e torna al corso” o “Salva e visualizza”

