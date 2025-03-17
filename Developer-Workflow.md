**# 1. Setup & Initialization**
**Clone the Repository**

git clone repo-url

cd project-folder

**Create a New Branch**
Follow the naming convention: feature/feature-name or bugfix/issue-name

git checkout -b feature/feature-name


**Setup Project**

flutter --version

flutter pub get

**# 3. Laravel Backend Developer Workflow**

Setup Laravel Project

**Install dependencies:**

composer install

Create .env file and configure database settings.

**Generate an application key:**

php artisan key:generate

**Run migrations & seed database:**

php artisan migrate --seed

Start Laravel development server:

php artisan serve


API Development & Testing

Develop API endpoints with proper authentication (Sanctum/Passport).

Test API using Postman or cURL.

Run PHPUnit tests:

php artisan test


**# 4. Code Integration & Collaboration**

Commit & Push Changes

**Ensure code follows standards:**

git status

git add .

git commit -m "Added feature X"

git push origin feature/<feature-name>

Create a Pull Request (PR)

Open a PR on GitHub/GitLab.

Add reviewers & provide a clear description.

Merge only after review approval.

