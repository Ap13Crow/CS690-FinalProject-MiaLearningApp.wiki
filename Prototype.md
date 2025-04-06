## High-Level Architecture

![image](https://github.com/user-attachments/assets/b4a972b6-08d8-4667-a85e-90712d22ee6a)

***

## Main Classes:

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