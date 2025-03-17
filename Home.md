<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📌 Naming Convention Guide for Project Teams</h1>
<h2>1️⃣ General Coding Standards</h2>
<p>✅ Use <strong>camelCase</strong> for variables and functions: <code inline="">getUserProfile()</code><br>
✅ Use <strong>PascalCase</strong> for class names: <code inline="">UserProfileScreen</code><br>
✅ Use <strong>snake_case</strong> for database tables and API routes: <code inline="">user_profiles</code><br>
✅ Keep names <strong>descriptive and meaningful</strong></p>
<hr>
<h2>2️⃣ Flutter (Mobile Development) Naming Conventions</h2>
<h3>📂 Folder &amp; File Naming</h3>
<p>Feature-based structure:</p>
<pre><code>lib/
  ├── features/
  │   ├── auth/
  │   │   ├── presentation/
  │   │   │   ├── login_screen.dart
  │   │   │   ├── register_screen.dart
  │   │   ├── data/
  │   │   │   ├── auth_repository.dart
  │   │   │   ├── auth_service.dart
  │   │   ├── domain/
  │   │   │   ├── auth_usecase.dart
</code></pre>
<ul>
<li><strong>File names</strong>: Use <code inline="">snake_case</code> (e.g., <code inline="">user_profile_screen.dart</code>)</li>
<li><strong>Widgets</strong>: Use <code inline="">PascalCase</code> (e.g., <code inline="">ProfileCard</code>)</li>
</ul>
<h3>📌 Variable &amp; Function Naming</h3>
<p>✅ Use <strong>camelCase</strong> for variables/functions</p>
<pre><code class="language-dart">String userName;
void fetchUserData() { }
</code></pre>
<p>✅ Constants in <strong>UPPER_CASE</strong></p>
<pre><code class="language-dart">const String BASE_URL = "https://api.example.com";
</code></pre>
<p>✅ Private variables use <code inline="">_underscorePrefix</code></p>
<pre><code class="language-dart">int _counter;
</code></pre>
<hr>
<h2>3️⃣ Git Branching Naming Conventions</h2>

Branch Name | Purpose
-- | --
main | Stable production release
develop | Latest completed development
mobile/{feature-name} | Mobile development (e.g., mobile/authentication)
api/{feature-name} | Backend API development (e.g., api/user-auth)
admin/{feature-name} | Admin panel features (e.g., admin/dashboard)
bugfix/{bug-name} | Bug fixes (e.g., bugfix/login-error)
hotfix/{hotfix-name} | Critical fixes (e.g., hotfix/crash-on-launch)


<hr>
<h2>5️⃣ Git Commit Message Guide</h2>
<h3>Format:</h3>
<pre><code>[type]: [short summary]

[Optional detailed description]
</code></pre>
<h3>✅ Example Messages</h3>
<p><strong>Feature Addition:</strong></p>
<pre><code>feat: add login functionality
</code></pre>
<p><strong>Bug Fix:</strong></p>
<pre><code>fix: resolve issue with login token expiration
</code></pre>
<p><strong>Refactoring:</strong></p>
<pre><code>refactor: optimize API response handling
</code></pre>
<hr></body></html><!--EndFragment-->
</body>
</html>