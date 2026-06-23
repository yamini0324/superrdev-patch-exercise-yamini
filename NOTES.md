Summary of changes

- Fixed backend search logic and status filtering in TaskRepository and TaskController.
- Removed artificial backend delay and added input validation, error handling, and logging.
- Aligned backend port with frontend proxy settings so local dev requests route correctly.
- Improved frontend behavior by resetting pagination when filters change and fixing loading/error state handling in useTasks.

What I chose not to change

- Kept the existing data model and native SQL approach to preserve the app structure and keep the diff small.

Biggest remaining risk

- Pagination is still applied in memory after fetching all results, which could become inefficient with larger data sets.

Tools and AI used

- Local Git and shell commands for inspection and saving.
- AI-assisted coding review to identify likely bugs, then manual adjustment.

Run instructions

cd backend
mvnw.cmd spring-boot:run

cd ../frontend
npm install
npm run dev
