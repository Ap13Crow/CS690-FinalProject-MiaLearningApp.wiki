## High-Level Architecture

![image](https://github.com/user-attachments/assets/b4a972b6-08d8-4667-a85e-90712d22ee6a)

***

## Domain model (Main Classes)
* Learner
  * Properties: ID(int), Name(string), Associated courses (List[number of courses(int), course(class), progress of course(int)])
* Course
  * Properties: ID(int), Name(string), Topics (List of Topics)
* Topic
  * Properties: ID(int), Name(string), Modules (Liste of Modules)
* Module
  * Properties: ID(int), IsCompleted(boolean), ModuleItems(list of Type(class))

ModuleItems(Subclasses):
* Quiz
  * Properties: ID(int), Title, CourseId, QuizDate, 
* Dictionary 
  * Properties: ID(int), Vocabulary (list of words), Meaning, ExampleSentence, IsLearned
* Note
  * Properties: ID(int), Title, Content, Tags (List), CreatedDate, ModifiedDate

(I assumed that a course has one or more topics divided into one or more modules. These modules have different types of items like quizzes, dictionaries, content, and associated notes.) 

* DataStore
  * Methods: SaveData(), LoadData()
* NoteManager, CourseManager, QuizManager, VocabularyManager
  * Each is responsible for adding, editing, deleting, and searching their entity.


![Domain Model-2](https://github.com/user-attachments/assets/37bd30e7-5184-4cfa-a818-f092c42eab20)

