## Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/index`
  * `QuestionIndex`
    * `QuestionIndexItem`
* `/users/:userId`
  * `Profile`
* `/questions/new`
  * `QuestionForm`
* `/questions/:questionId`
  * `QuestionShow`
  * `AnswerIndex`
    * `AnswerIndexItem`
* `/questions/:questionId/edit`
  * `QuestionForm`