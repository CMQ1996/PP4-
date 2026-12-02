# NewsHub

Developer: Cormac McQuillan ([CMQ1996](https://github.com/CMQ1996))

[![GitHub commit activity](https://img.shields.io/github/commit-activity/t/CMQ1996/PP4-)](https://github.com/CMQ1996/PP4-/commits/main)
[![GitHub last commit](https://img.shields.io/github/last-commit/CMQ1996/PP4-)](https://github.com/CMQ1996/PP4-/commits/main)
[![GitHub repo size](https://img.shields.io/github/repo-size/CMQ1996/PP4-)](https://github.com/CMQ1996/PP4-)
[![Deployment](https://img.shields.io/badge/deployment-Heroku-purple)](https://newshub-375e1bb9307c.herokuapp.com/)

---

## Project Introduction and Rationale

NewsHub is a **full-stack news-sharing web application written using Python and Django**.

The website allows users to browse news articles, publish their own posts and interact with other users through comments.

Visitors can read articles without creating an account. Registered users can create, edit and delete their own posts and comments.

The project was created to provide a simple platform for sharing news and discussing current events while developing my understanding of full-stack web development.

NewsHub demonstrates user authentication, CRUD functionality, relational databases, responsive design and cloud deployment.

[View the live NewsHub website](https://newshub-375e1bb9307c.herokuapp.com/)

### Responsive Website Preview

NewsHub is designed to adapt to desktop, tablet and mobile
screen sizes.

The following screenshots were captured using Google Chrome
and Chrome DevTools on the deployed website.

#### Desktop / Laptop

![Desktop Preview](documentation/responsiveness/desktop.png)

#### Tablet

![Tablet Preview](documentation/responsiveness/tablet.png)

#### Mobile

![Mobile Preview](documentation/responsiveness/mobile.png)

---

## UX (User Experience)

### 1. Strategy

**Purpose**

- Provide a platform for sharing and reading news articles.
- Allow users to interact through posts and comments.
- Demonstrate full-stack web development using Django.

**User Needs**

- Simple and intuitive navigation.
- Easy registration and login.
- Ability to read articles without registering.
- Ability to manage personal posts and comments.
- A consistent and responsive website layout.

**Project Goals**

- Demonstrate full CRUD functionality.
- Implement user authentication and authorisation.
- Store information using a PostgreSQL database.
- Protect content from unauthorised modification.
- Deploy a functional website to Heroku.

---

### 2. Scope

**Features**

- Homepage displaying news articles.
- Individual article pages.
- User registration, login and logout.
- Create, read, update and delete news posts.
- Create, read, update and delete comments.
- User ownership and permission checks.
- Delete confirmation pages.
- Django administration panel.
- Responsive CSS styling.
- Custom favicon.

---

### 3. Structure

**User Flow**

1. The user opens the NewsHub homepage.
2. The user browses available news articles.
3. The user selects an article to read.
4. The user registers or logs in to participate.
5. Authenticated users can publish articles and leave comments.
6. Users can edit or delete their own content.
7. Users can log out when finished.

---

### 4. Skeleton

**Layout**

- Consistent website header and navigation.
- Central content area displaying news articles.
- Clearly labelled forms and buttons.
- Individual article pages with comment sections.
- Confirmation pages to prevent accidental deletion.
- Consistent website footer.

### Wireframes

The following retrospective wireframes were created using
Draw.io to illustrate the structure and responsive layout
of NewsHub.

The wireframes were created manually after development,
with guidance from ChatGPT.

#### Desktop Homepage

![Desktop Homepage Wireframe](documentation/wireframes/homepage-desktop.png)

#### Mobile Homepage

![Mobile Homepage Wireframe](documentation/wireframes/homepage-mobile.png)

---

### 5. Surface

**Visual Design**

NewsHub uses a simple and consistent visual design to make articles easy to read and the website easy to navigate.

#### Colour Scheme

NewsHub uses a navy blue, white and grey colour scheme to provide
a clean and consistent appearance suitable for a news-sharing
website.

| Colour | Hex Code | Purpose |
|---|---|---|
| Dark Navy | `#142d4e` | Header, footer and button hover |
| Blue | `#174a7e` | Links and buttons |
| Light Grey | `#f4f6f8` | Website background |
| White | `#ffffff` | Article backgrounds, header, footer and button text |
| Dark Grey | `#263238` | Main body text |
| Light Grey | `#dddddd` | Article borders |
| Grey | `#cccccc` | Form field borders |

#### Typography

Arial is used as the primary font throughout NewsHub, with
Helvetica and sans-serif as fallback fonts.

These fonts provide a simple and readable appearance without
requiring external font libraries.

| Element | Styling |
|---|---|
| Primary font | Arial |
| Fallback fonts | Helvetica, sans-serif |
| Desktop site title | 36px |
| Mobile site title | 28px |
| Button text | 16px |
| Body line height | 1.6 |

A CSS media query adjusts the site title size and content
spacing on screens with a maximum width of 768 pixels,
helping maintain readability across different devices.

## User Stories

| Target | Expectation | Outcome |
|---|---|---|
| As a visitor | I want to view news articles | So that I can browse available content. |
| As a visitor | I want to read individual articles | So that I can view their full content. |
| As a visitor | I want to register an account | So that I can participate in the community. |
| As a registered user | I want to log in | So that I can access my account. |
| As a registered user | I want to create news posts | So that I can share information. |
| As a registered user | I want to edit my posts | So that I can correct or update information. |
| As a registered user | I want to delete my posts | So that I can remove unwanted content. |
| As a registered user | I want to leave comments | So that I can discuss news articles. |
| As a registered user | I want to edit my comments | So that I can correct mistakes. |
| As a registered user | I want to delete my comments | So that I can remove unwanted comments. |
| As a registered user | I want my content protected | So that other users cannot modify it. |
| As a registered user | I want to log out | So that I can securely end my session. |
| As an administrator | I want to manage website content | So that I can maintain the application. |
| As a user | I want a responsive website | So that I can access it on different devices. |

---

## Features

### Homepage — Logged Out

Visitors can browse the latest news posts without creating
an account. Each post displays a title, content preview,
author and publication date.

![Logged Out Homepage](documentation/features/homepage-guest.png)

### Homepage — Logged In

Authenticated users receive a personalised welcome message
and can access the Create Post and Log Out options.

![Logged In Homepage](documentation/features/homepage-user.png)

### User Registration

New users can create an account using the registration form
provided by Django Allauth.

![Registration Page](documentation/features/signup.png)

### User Login

Registered users can securely log in using their username
and password.

![Login Page](documentation/features/login.png)

### Article Detail

Users can select a news post to read its full content,
view the author and publication date, and read comments.

![Article Detail](documentation/features/post-detail.png)

### Create Post

Authenticated users can publish news articles by completing
the title and content fields.

![Create Post](documentation/features/create-post.png)

### Edit Post

Users can edit their own news posts. The editing form
displays the existing title and content.

![Edit Post](documentation/features/edit-post.png)

### Delete Post

Users can delete their own news posts. A confirmation
page helps prevent accidental deletion and provides
an option to cancel.

![Delete Post](documentation/features/delete-post.png)

### Comments

Authenticated users can participate in discussions by
submitting comments on individual news articles.

![Comments Section](documentation/features/comments.png)

### Edit Comment

Users can update their own comments using a prepopulated
editing form.

![Edit Comment](documentation/features/edit-comment.png)

### Delete Comment

Users can delete their own comments after confirming
their decision. A Cancel link allows users to return
without deleting the comment.

![Delete Comment](documentation/features/delete-comment.png)

### User Permissions

Authentication and ownership checks restrict the creation,
editing and deletion of content to authorised users.

Visitors can read articles and comments but must register
and log in to contribute content.

### Responsive Design

NewsHub uses CSS media queries and flexible content layouts
to accommodate desktop, tablet and mobile screen sizes.

### Favicon

A custom NewsHub favicon provides consistent website
branding within browser tabs.

### CRUD Functionality

NewsHub implements full Create, Read, Update and Delete
(CRUD) functionality for news posts and comments.

| Operation | News Posts | Comments |
|---|---|---|
| Create | Publish a news post | Submit a comment |
| Read | View news articles | Read comments |
| Update | Edit own news post | Edit own comment |
| Delete | Delete own news post | Delete own comment |

## Database Design

NewsHub uses a PostgreSQL relational database hosted using Neon.

Django models are used to define the database structure and manage relationships between users, posts and comments.

### User Model

The application uses Django's built-in User model to manage user accounts and authentication.

### Post Model

| Field | Purpose |
|---|---|
| id | Unique identifier |
| title | News article title |
| content | Main article content |
| author | User who created the article |
| created_at | Date and time of creation |

### Comment Model

| Field | Purpose |
|---|---|
| id | Unique identifier |
| post | Associated news article |
| author | User who created the comment |
| body | Comment content |
| created_at | Date and time of creation |

### Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USER ||--o{ POST : creates
    USER ||--o{ COMMENT : writes
    POST ||--o{ COMMENT : contains

    USER {
        int id PK
        string username
        string email
        string password
    }

    POST {
        int id PK
        string title
        text content
        int author_id FK
        datetime created_at
    }

    COMMENT {
        int id PK
        int post_id FK
        int author_id FK
        text body
        datetime created_at
    }
```

The diagram represents the main relationships used within NewsHub. The Django User model contains additional fields not shown in this simplified diagram.

The Entity Relationship Diagram (ERD) was created using
[Mermaid](https://mermaid.js.org/) with assistance from ChatGPT,
based on the Django models and database relationships
implemented within NewsHub.

Django manages user passwords using secure password hashing
rather than storing passwords as plain text.

### Database Relationships

- One user can create multiple news posts.
- One user can create multiple comments.
- One news post can contain multiple comments.
- Each post belongs to one author.
- Each comment belongs to one author and one news post.

### Django Forms

The application uses Django ModelForms to process user input.

- `PostForm`: Used to create and edit news posts.
- `CommentForm`: Used to create and edit comments.

### Django Views

| Function | Purpose |
|---|---|
| `post_list()` | Displays available news posts. |
| `post_detail()` | Displays an individual post and its comments, and processes new comments. |
| `post_create()` | Allows authenticated users to create posts. |
| `post_edit()` | Allows authors to update their posts. |
| `post_delete()` | Allows authors to delete their posts. |
| `comment_edit()` | Allows authors to update their comments. |
| `comment_delete()` | Allows authors to delete their comments. |

---

## Agile Methodology

NewsHub was organised using Agile principles, with
functionality divided into user stories and prioritised
according to the requirements of the application.

### GitHub Projects

GitHub Projects provides a Kanban-style project board
for organising user stories, tracking tasks and recording
the completion of functionality.

The project board contains five workflow stages:

- Backlog
- Ready
- In Progress
- In Review
- Done

User stories were created as GitHub Issues, with acceptance
criteria defining the expected functionality.

[View the Agile Project Board](https://github.com/users/CMQ1996/projects/3/views/1)

![Agile Project Board](documentation/agile/agile-board.png)

### User Story Completion and Project Goals

| Issue | User Story | Project Goal | Status |
|---|---|---|---|
| [#1](https://github.com/CMQ1996/PP4-/issues/1) | Browse and read news articles | Accessible news content | Completed |
| [#2](https://github.com/CMQ1996/PP4-/issues/2) | Register, log in, log out and protect user content | Authentication and authorisation | Completed |
| [#3](https://github.com/CMQ1996/PP4-/issues/3) | Create news posts | Post CRUD functionality | Completed |
| [#4](https://github.com/CMQ1996/PP4-/issues/4) | Edit own news posts | Post CRUD functionality | Completed |
| [#5](https://github.com/CMQ1996/PP4-/issues/5) | Delete own news posts | Post CRUD functionality | Completed |
| [#6](https://github.com/CMQ1996/PP4-/issues/6) | Add comments | Community interaction | Completed |
| [#7](https://github.com/CMQ1996/PP4-/issues/7) | Edit and delete own comments | Comment CRUD functionality | Completed |
| [#8](https://github.com/CMQ1996/PP4-/issues/8) | Upvote news posts | Additional user interaction | Deferred |
| [#9](https://github.com/CMQ1996/PP4-/issues/9) | Manage website content as an administrator | Secure content administration | Completed |
| [#10](https://github.com/CMQ1996/PP4-/issues/10) | Access the website on different devices | Responsive and accessible design | Completed |

The 14 implemented user stories documented in this README
are represented across nine completed GitHub Issues.
Related user stories are grouped together where appropriate.

### MoSCoW Prioritisation

The MoSCoW prioritisation method was used to distinguish
essential functionality from potential future improvements.

The following table summarises the final project priorities.

| Priority | Functionality |
|---|---|
| Must Have | Registration, authentication, viewing news posts, post CRUD, ownership protection, administration and responsive design |
| Should Have | Comment CRUD functionality |
| Could Have | Upvoting news posts, search and additional interaction features |
| Won't Have (This Release) | Advanced recommendation systems and real-time notifications |

### Project Progress

Nine of the ten GitHub Issues have been completed.

The upvoting feature remains in the backlog as a potential
future improvement.

Issues #9 and #10 were documented retrospectively during
the final project review to reflect administration and
responsive design functionality already implemented.

The project board was updated during the final documentation
stage to accurately reflect the functionality delivered.

### Version Control

Git and GitHub were used throughout development to record
changes, implement functionality, resolve bugs and maintain
the project's source code.

[View GitHub Issues](https://github.com/CMQ1996/PP4-/issues)

[View GitHub Commit History](https://github.com/CMQ1996/PP4-/commits/main/)
## Testing

NewsHub was tested throughout development to ensure that
its functionality, responsiveness and user permissions
worked as intended.

Testing was performed on both the local development
environment and the deployed Heroku application.

### Code Validation

#### HTML Validation

The HTML pages were tested using the
[W3C HTML Validator](https://validator.w3.org/).

| Page | Result |
|---|---|
| Homepage | Pass |
| Login | Pass |
| Registration | Pass |
| Create Post | Pass |
| Article Detail | Pass |
| Edit Post | Pass |
| Delete Post | Pass |
| Edit Comment | Pass |
| Delete Comment | Pass |
| Logged-in Article Detail | Pass |

All ten validation checks returned no errors or warnings.

#### CSS Validation

The stylesheet was tested using the
[W3C CSS Validator](https://jigsaw.w3.org/css-validator/).

| File | Result |
|---|---|
| style.css | No errors found |

#### Python Validation

Python code was checked against PEP 8 standards using
[pycodestyle](https://pypi.org/project/pycodestyle/).

The following command was used:

```bash
pycodestyle news config --exclude=migrations
```

Following the correction of formatting issues, the
final check returned no reported violations.

#### Django System Check

The following command was used to check the Django
application for configuration issues:

```bash
python manage.py check
```

The result was:

```text
System check identified no issues (0 silenced).
```
### Code Validation Evidence

#### HTML Validation Screenshots

<details>
<summary>Homepage</summary>

![Homepage Validation](documentation/validation/html-homepage.png)

</details>

<details>
<summary>Login</summary>

![Login Validation](documentation/validation/html-login.png)

</details>

<details>
<summary>Registration</summary>

![Registration Validation](documentation/validation/html-signup.png)

</details>

<details>
<summary>Create Post</summary>

![Create Post Validation](documentation/validation/html-create-post.png)

</details>

<details>
<summary>Article Detail</summary>

![Article Detail Validation](documentation/validation/html-post-detail.png)

</details>

<details>
<summary>Edit Post</summary>

![Edit Post Validation](documentation/validation/html-edit-post.png)

</details>

<details>
<summary>Delete Post</summary>

![Delete Post Validation](documentation/validation/html-delete-post.png)

</details>

<details>
<summary>Edit Comment</summary>

![Edit Comment Validation](documentation/validation/html-edit-comment.png)

</details>

<details>
<summary>Delete Comment</summary>

![Delete Comment Validation](documentation/validation/html-delete-comment.png)

</details>

<details>
<summary>Logged-in Article Detail</summary>

![Logged-in Article Validation](documentation/validation/html-post-detail-user.png)

</details>

#### CSS Validation Screenshot

![CSS Validation](documentation/validation/css-validation.png)

#### Python and Django Validation Screenshot

![Python and Django Validation](documentation/validation/python-django-validation.png)

### Responsiveness Testing

NewsHub was tested using Google Chrome and Chrome DevTools
to ensure that the website adapts to different screen sizes.

The website was checked for readable text, appropriate
content spacing, navigation visibility and horizontal overflow.

| Device | Testing Method | Result |
|---|---|---|
| Desktop / Laptop | Google Chrome | Pass |
| iPad Pro 13-inch | Chrome DevTools | Pass |
| iPhone 16 Pro Max | Chrome DevTools | Pass |

#### Desktop / Laptop

![Desktop Testing](documentation/responsiveness/desktop.png)

#### Tablet

![Tablet Testing](documentation/responsiveness/tablet.png)

#### Mobile

![Mobile Testing](documentation/responsiveness/mobile.png)

#### Mobile Article Detail

![Mobile Article Detail](documentation/responsiveness/mobile-post-detail.png)

The tested layouts displayed correctly across the selected
screen sizes, with no visible horizontal overflow.

Tablet and mobile testing was performed using device
emulation in Chrome DevTools rather than physical devices.

### Browser Compatibility

NewsHub was tested across three web browsers to check
website rendering, styling and navigation.

| Browser | Result |
|---|---|
| Google Chrome | Pass |
| Microsoft Edge | Pass |
| Mozilla Firefox | Pass |

No significant compatibility issues were observed during
the browser checks performed.

#### Google Chrome

![Chrome Testing](documentation/responsiveness/desktop.png)

#### Microsoft Edge

![Edge Testing](documentation/browsers/edge.png)

#### Mozilla Firefox

![Firefox Testing](documentation/browsers/firefox.png)

### Lighthouse Testing

Google Chrome Lighthouse was used to evaluate the
performance, accessibility, best practices and SEO
of the deployed NewsHub homepage on both mobile
and desktop devices.

| Category | Mobile | Desktop |
|---|---:|---:|
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 90 | 90 |

All four categories achieved scores within the green
range on both devices. SEO remains an opportunity
for future improvement.

Lighthouse testing was focused on the homepage,
with other pages covered separately through manual
functional testing and code validation.

#### Mobile Lighthouse Results

![Mobile Lighthouse Results](documentation/lighthouse/homepage-mobile.png)

#### Desktop Lighthouse Results

![Desktop Lighthouse Results](documentation/lighthouse/homepage-desktop.png)

### JavaScript Testing

NewsHub does not implement custom JavaScript.
Application functionality is handled through Django,
Python, HTML and CSS.

Interactive functionality was assessed through manual
functional testing, including form submissions,
authentication, navigation and CRUD operations.

No separate custom JavaScript tests were performed.

### Defensive Programming

Defensive programming was implemented throughout
NewsHub to protect user content, restrict unauthorised
actions and maintain data integrity.

| Feature | Expected Behaviour | Result |
|---|---|---|
| Create Post | Only authenticated users can create posts. | Pass |
| Edit Post | Only the post author can edit their post. | Pass |
| Delete Post | Only the post author can delete their post. | Pass |
| Create Comment | Only authenticated users can submit comments. | Pass |
| Edit Comment | Only the comment author can edit their comment. | Pass |
| Delete Comment | Only the comment author can delete their comment. | Pass |
| Unauthorised Access | Users attempting to modify another user's content receive a 403 Forbidden response. | Pass |
| Protected Pages | Unauthenticated users attempting to access protected pages are redirected to the login page. | Pass |
| Delete Confirmation | Users are presented with a confirmation page before deleting content. | Pass |

Django's built-in security features are also used,
including:

- CSRF protection.
- Secure password hashing.
- Authentication and authorisation.
- Server-side form validation.
- Environment variables for sensitive credentials.
- Clickjacking protection.
- HTTPS enforcement in production.

These measures help protect the application and
prevent unauthorised modification of user content.

### User Notification Testing

Django's built-in messages framework provides feedback
to users following successful changes to posts and comments.

Notifications display with a green background and
automatically fade out after seven seconds.

| Action | Expected Notification | Result |
|---|---|---|
| Create Post | Post successfully created. | Pass |
| Edit Post | Post successfully updated. | Pass |
| Delete Post | Post successfully deleted. | Pass |
| Add Comment | Comment successfully added. | Pass |
| Edit Comment | Comment successfully updated. | Pass |
| Delete Comment | Comment successfully deleted. | Pass |

All six notifications were successfully tested in the
local development environment.

The updated application was deployed to Heroku and
notification functionality was confirmed on the live website.

The modified HTML, CSS and Python code were revalidated
with no reported errors.

#### Notification Testing Evidence

<details>
<summary>Create Post Notification</summary>

![Create Post Notification](documentation/notifications/create-post.png)

</details>

<details>
<summary>Edit Post Notification</summary>

![Edit Post Notification](documentation/notifications/edit-post.png)

</details>

<details>
<summary>Delete Post Notification</summary>

![Delete Post Notification](documentation/notifications/delete-post.png)

</details>

<details>
<summary>Add Comment Notification</summary>

![Add Comment Notification](documentation/notifications/add-comment.png)

</details>

<details>
<summary>Edit Comment Notification</summary>

![Edit Comment Notification](documentation/notifications/edit-comment.png)

</details>

<details>
<summary>Delete Comment Notification</summary>

![Delete Comment Notification](documentation/notifications/delete-comment.png)

</details>

The screenshots were captured during local development
and include notifications before and after the final
CSS styling was applied.

### User Story Testing

The following user stories were reviewed against
the implemented features and functional testing
of NewsHub.

| User Story | Outcome | Result |
|---|---|---|
| As a visitor, I want to browse news posts. | The homepage displays available news posts. | Pass |
| As a visitor, I want to read full articles. | Individual articles can be opened and read. | Pass |
| As a visitor, I want to register an account. | Users can register through the signup page. | Pass |
| As a registered user, I want to log in. | Users can access their accounts. | Pass |
| As a registered user, I want to create posts. | Authenticated users can publish news posts. | Pass |
| As a registered user, I want to edit my posts. | Post authors can update their content. | Pass |
| As a registered user, I want to delete my posts. | Post authors can delete their content. | Pass |
| As a registered user, I want to comment on articles. | Authenticated users can submit comments. | Pass |
| As a registered user, I want to edit my comments. | Comment authors can update their comments. | Pass |
| As a registered user, I want to delete my comments. | Comment authors can delete their comments. | Pass |
| As a registered user, I want my content protected. | Ownership checks prevent unauthorised modifications. | Pass |
| As a registered user, I want to log out. | Users can securely end their session. | Pass |
| As an administrator, I want to manage website content. | Django provides an administration interface. | Implemented |
| As a user, I want to access the website on different devices. | Responsive layouts were tested on desktop, tablet and mobile viewports. | Pass |

Supporting screenshots are provided throughout the
Features and Testing sections of this README.

### Bugs and Fixes

Several issues were identified and resolved during
the development and testing of NewsHub.

#### Fixed Bugs

| Bug | Cause | Resolution |
|---|---|---|
| CSS styling not displaying | Static file configuration and unsaved CSS changes. | Configured WhiteNoise, saved the stylesheet and collected static files. |
| Delete Post page not working | The template incorrectly contained comment deletion code. | Replaced the template with the correct post deletion form and retested successfully. |
| Delete Comment template error | The template filename did not match the filename referenced in the view. | Renamed the template to match the view. |
| Python validation errors | Long lines and incorrect blank line formatting. | Corrected the formatting and successfully reran pycodestyle. |
| Local development server HTTPS error | The browser attempted to access the local HTTP server using HTTPS. | Accessed the local development server using HTTP. |

#### Testing Limitations

The Am I Responsive tool could not display the
deployed website because Django's clickjacking
protection prevents the website from being embedded
in an external iframe.

Rather than disabling this security feature,
responsiveness was tested manually using Chrome
DevTools.

#### Known Issues and Limitations

- Lighthouse identified an opportunity to improve SEO.
- Email verification is not currently enabled.
- Password reset functionality has not been fully tested.

No outstanding bugs affecting the core post and
comment CRUD functionality were identified during
the final functional testing.

## Future Features

Although NewsHub provides the core functionality
required for a news and discussion platform, several
features could be introduced in future releases.

- **Search Functionality:** Allow users to search
  for articles using keywords.

- **News Categories:** Organise articles into
  categories such as technology, business, sport
  and entertainment.

- **Article Images:** Allow users to upload images
  alongside their news posts.

- **User Profiles:** Provide individual profile
  pages displaying user information and published
  articles.

- **Likes and Reactions:** Allow users to interact
  with articles through likes and reactions.

- **Content Moderation:** Introduce reporting and
  moderation tools for inappropriate content.

- **Email Verification:** Require users to verify
  their email addresses when registering.

- **SEO Improvements:** Further optimise the
  website for search engines.

These features would improve user engagement,
content discovery, security and the overall
user experience.

## Deployment

NewsHub was deployed using Heroku, with GitHub
providing version control and Neon providing the
PostgreSQL database.

The live application can be accessed here:

[NewsHub Live Website](https://newshub-375e1bb9307c.herokuapp.com/)

### Heroku Deployment

The following steps outline the deployment process:

1. Create an account on [Heroku](https://www.heroku.com/).
2. Select **New** and **Create new app**.
3. Enter a unique application name and select a region.
4. Navigate to the **Settings** tab.
5. Open **Config Vars** and configure the required
   environment variables:

   | Key | Value |
   |---|---|
   | SECRET_KEY | Your Django secret key |
   | DATABASE_URL | Your PostgreSQL database connection URL |

6. Navigate to the **Deploy** tab.
7. Select GitHub as the deployment method.
8. Connect the NewsHub GitHub repository.
9. Select the main branch.
10. Click **Deploy Branch** under Manual Deploy.
11. Once deployment is successful, select **Open app**.

WhiteNoise is used to serve static files in production,
and Neon provides persistent PostgreSQL database storage.

Sensitive credentials are stored in environment
variables rather than committed to GitHub.

### Local Deployment

To run NewsHub locally:

1. Clone the repository:

   ```bash
   git clone https://github.com/CMQ1996/PP4-.git
   ```

2. Navigate into the project directory:

   ```bash
   cd PP4-
   ```

3. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Activate the virtual environment on Windows:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

5. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Create a `.env` file in the project root containing
   your own development credentials:

   ```text
   SECRET_KEY=your-secret-key
   DATABASE_URL=your-development-database-url
   ```

7. Apply the database migrations:

   ```bash
   python manage.py migrate
   ```

8. Create a superuser if administration access is required:

   ```bash
   python manage.py createsuperuser
   ```

9. Check the Django configuration:

   ```bash
   python manage.py check
   ```

10. Start the development server:

    ```bash
    python manage.py runserver
    ```

11. Open the application at:

    http://127.0.0.1:8000/

### Forking the Repository

1. Navigate to the
   [NewsHub GitHub repository](https://github.com/CMQ1996/PP4-).
2. Click the **Fork** button.
3. Select your GitHub account.
4. Click **Create fork**.

This creates a separate copy of the repository
that can be modified without affecting the original project.

### Cloning the Repository

1. Navigate to the NewsHub GitHub repository.
2. Click the green **Code** button.
3. Select HTTPS and copy the repository URL.
4. Open a terminal in your preferred development environment.
5. Run `git clone` followed by the copied URL.

## Credits and Acknowledgements

### Technical Resources

- [Django](https://docs.djangoproject.com/) - Web
  development framework.
- [Django Allauth](https://docs.allauth.org/) -
  User authentication and registration.
- [Python](https://docs.python.org/3/) -
  Backend programming language.
- [W3Schools](https://www.w3schools.com/) -
  Learning and reference resources for HTML, CSS
  and Python.
- [WhiteNoise](https://whitenoise.readthedocs.io/) -
  Production static file management.
- [Heroku](https://www.heroku.com/) -
  Application hosting and deployment.
- [Neon](https://neon.tech/) - PostgreSQL database
  hosting, accessed through the database resource
  provided by Code Institute.
- [GitHub](https://github.com/) - Version control
  and source code hosting.
- [W3C HTML Validator](https://validator.w3.org/) -
  HTML validation.
- [W3C CSS Validator](https://jigsaw.w3.org/css-validator/) -
  CSS validation.
- [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/) -
  Performance, accessibility, best practices and SEO testing.

### Content and Design

- [Favicon.io](https://favicon.io/) was used to
  generate the website's favicon files.
- [Nvidia](https://www.nvidia.com/en-us/data-center/)
  provided reference information for the sample
  article about artificial intelligence and GPUs.
- [Draw.io](https://app.diagrams.net/) was used
  to create the website wireframes.
- [Mermaid](https://mermaid.js.org/) was used
  to present the Entity Relationship Diagram.

### Acknowledgements

- Code Institute for providing the Full Stack Software
  Development course, learning materials and PostgreSQL
  database resource.

- [Django Blog by LinusBwana](https://github.com/LinusBwana/django-blog)
  Was used as inspiration and reference for this Django site. 

- [ChatGPT](https://chatgpt.com/) was used to
  assist with development, code suggestions,
  debugging, troubleshooting, testing guidance,
  database visualisation and README documentation.