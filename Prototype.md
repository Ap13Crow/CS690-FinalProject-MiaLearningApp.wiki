## High-Level Architecture

![image](https://github.com/user-attachments/assets/b4a972b6-08d8-4667-a85e-90712d22ee6a)

***

## Domain model (Main Classes)

* Note
  * Properties: Id, Title, Content, Tags (List), CreatedDate, ModifiedDate
* Course
  * Properties: Id, Name, Modules (List of Module)
* Module
  * Properties: Id, Title, IsCompleted
* Quiz
  * Properties: Id, Title, CourseId, QuizDate, Topics (List of Topic)
* Topic
  * Properties: Id, Title, AssociatedNotes (List of Note references), MasteryLevel
* VocabularyItem
  * Properties: Id, Word, Meaning, ExampleSentence, IsLearned
* DataStore
  * Methods: SaveData(), LoadData()
* NoteManager, CourseManager, QuizManager, VocabularyManager
  * Each responsible for adding, editing, deleting, and searching their entity.

## Data structure

![Data structure CS690 project](https://github.com/user-attachments/assets/a3175a85-a543-4faf-853c-875bb87fc7a4)