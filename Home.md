<html>
<body>
<h1><strong>📌 Naming Convention Guide for Project Teams</strong></h1>
<h2><strong>1️⃣ General Coding Standards</strong></h2>
<p>✅ Use <strong>camelCase</strong> for variables and functions: <code inline="">getUserProfile()</code><br>
✅ Use <strong>PascalCase</strong> for class names: <code inline="">UserProfileScreen</code><br>
✅ Use <strong>snake_case</strong> for database tables and API routes: <code inline="">user_profiles</code><br>
✅ Keep names <strong>descriptive and meaningful</strong></p>
<hr>
<h2><strong>2️⃣ Flutter (Mobile Development) Naming Conventions</strong></h2>
<h3><strong>📂 Folder &amp; File Naming</strong></h3>
<ul>
<li>Feature-based structure:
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
</li>
<li>File names: <strong>snake_case</strong> (<code inline="">user_profile_screen.dart</code>)</li>
<li>Widgets: <strong>PascalCase</strong> (<code inline="">ProfileCard</code>)</li>
</ul>
<h3><strong>📌 Variable &amp; Function Naming</strong></h3>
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
<h3><strong>📌 Git Branching for Flutter</strong></h3>

Branch Name | Purpose
-- | --
main | Stable production release
develop | Latest completed development
feature/{feature-name} | New feature (e.g., feature/authentication)
bugfix/{bug-name} | Bug fixes (e.g., bugfix/login-error)
hotfix/{hotfix-name} | Critical fixes (e.g., hotfix/crash-on-launch)


<hr>
<h1><strong>5️⃣ Git Commit Message Guide</strong></h1>
<p>Format:</p>
<pre><code>[type]: [short summary]

[Optional detailed description]
</code></pre>
<h3><strong>✅ Example Messages</strong></h3>
<p>✅ <strong>Feature Addition:</strong></p>
<pre><code>feat: add login functionality
</code></pre>
<p>✅ <strong>Bug Fix:</strong></p>
<pre><code>fix: resolve issue with login token expiration
</code></pre>
<p>✅ <strong>Refactoring:</strong></p>
<pre><code>refactor: optimize API response handling
</code></pre>
<hr>
<p>This guide ensures <strong>consistency, efficiency, and clarity</strong> in your <strong>Flutter &amp; Laravel</strong> project. Would you like me to generate a <strong>README template</strong> with this? 🚀</p></body></html><!--EndFragment-->
</body>
</html>