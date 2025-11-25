Welcome to the COMP3607_Jeopardy_ProjectTest wiki!


Welcome to the COMP3607_Jeopardy_Project wiki!

Group 4 Cidney-Leigh Wilson Bellamy, Satyam Mahadeo, Isaiah Rambhajan

Design Patterns Used:

The Observer Pattern (Behavioral Pattern) was chosen since it is best suited for establishing one-to-many dependencies between objects. It was utilized to automatically notify and update multiple objects based on certain changes or choices made by one object which ensured timely notifications and can synchronize actions accordingly. Observer Pattern: Used for GameEventLogPublisher, GameObserver, OutputEventLogger, and CsvEventLogger

The Command Pattern (Behavioral Pattern) was chosen since it encapsulates requests as objects, allowing for queuing of requests as well as logging of requests. Command Pattern: Used as Action interface with ChooseQuestionAction, AnswerQuestionAction and CheckQuestionAction.

The Strategy Pattern (Behavioral Pattern) was used since one object's behavior needed to be altered at runtime by sub-objects (or its subclasses). It also adhered to the SOLID principles namely Open/Closed Principle and Single Responsibility Principle. Strategy Pattern: Used FileFormatStrategy interface with CsvFormatStrategy, JsonFormatStrategy and XmlFormatStrategy

Class Diagram [COMP 3607 Project.drawio-1.pdf](https://github.com/user-attachments/files/23731603/COMP.3607.Project.drawio-1.pdf)