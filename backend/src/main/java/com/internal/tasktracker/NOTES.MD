# NOTES.md
 Summary of Changes

* Fixed SQL search query operator precedence in TaskRepository.
* Added validation for invalid status values and pagination parameters.
* Replaced System.out.println() with SLF4J logging.
* Removed unnecessary delay from the controller.
* Added safer error handling and consistent API responses.
* Reset pagination when filters change in the frontend.
* Fixed frontend loading and error-state handling.
* Aligned backend and frontend ports for local development.

What I Chose Not to Change

I did not refactor the repository layer to use Spring Data pagination or Criteria API because the goal was to fix existing bugs with minimal code changes.

Biggest Remaining Risk

The application still relies on native SQL queries, which may become harder to maintain and optimize as the project grows.

Tools and AI Used

Used Git for version control and an AI assistant to help identify potential issues and review fixes. All code changes were manually reviewed, tested, and adjusted before submission.
