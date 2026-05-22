# QuirkStream - 5EDXETO

![Ruby Version](https://img.shields.io/badge/Ruby-3.2.2-red.svg?style=for-the-badge&logo=ruby)
![Rails Version](https://img.shields.io/badge/Rails-7.1.3-blue.svg?style=for-the-badge&logo=rubyonrails)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15.0-blue.svg?style=for-the-badge&logo=postgresql)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)
![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg?style=for-the-badge)
![Test Coverage](https://img.shields.io/badge/Coverage-95%25-brightgreen.svg?style=for-the-badge)
![Code Climate](https://img.shields.io/badge/Code%20Climate-A+-orange.svg?style=for-the-badge)

Welcome to QuirkStream - 5EDXETO! This repository hosts the source code for a unique and vibrant online platform dedicated to celebrating the unconventional. If you have an odd idea, a peculiar project, a whimsical creation, or a thought that just doesn't quite fit anywhere else, QuirkStream is your digital home. "5EDXETO" serves as our internal project identifier, signifying a specific iteration or track within our development journey, adding a touch of exclusive character to our quirky world.

---

## Table of Contents

*   [About the Project](#about-the-project)
    *   [What is QuirkStream?](#what-is-quirkstream)
    *   [The Philosophy Behind the Quirk](#the-philosophy-behind-the-quirk)
    *   [Why "5EDXETO"?](#why-5edxeto)
    *   [Technology Stack](#technology-stack)
*   [Key Features](#key-features)
    *   [User Authentication & Profile Management](#user-authentication--profile-management)
    *   [Quirk Creation & Management](#quirk-creation--management)
    *   [Discovery & Exploration](#discovery--exploration)
    *   [Rich Interaction & Community Building](#rich-interaction--community-building)
    *   [Real-time Notifications](#real-time-notifications)
    *   [Administrative Tools (Future)](#administrative-tools-future)
    *   [Responsive Design](#responsive-design)
*   [Installation Guide](#installation-guide)
    *   [Prerequisites](#prerequisites)
    *   [Step-by-Step Setup](#step-by-step-setup)
    *   [Environment Variables](#environment-variables)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
    *   [Running Background Workers (Optional)](#running-background-workers-optional)
*   [Usage](#usage)
    *   [Registering an Account](#registering-an-account)
    *   [Creating Your First Quirk](#creating-your-first-quirk)
    *   [Exploring the Stream](#exploring-the-stream)
    *   [Interacting with Other Quirks](#interacting-with-other-quirks)
*   [Technologies Used](#technologies-used)
*   [Project Structure](#project-structure)
*   [Testing](#testing)
*   [Future Enhancements / Roadmap](#future-enhancements--roadmap)
*   [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
    *   [Code of Conduct](#code-of-conduct)
*   [License](#license)
*   [Acknowledgements](#acknowledgements)

---

## About the Project

### What is QuirkStream?

QuirkStream - 5EDXETO is not just another social platform; it's a sanctuary for the extraordinary, a showcase for the singular, and a bustling bazaar for the bizarre (in the best possible way!). Imagine a place where your peculiar inventions, your deeply niche hobbies, your avant-garde art, your philosophical musings on the nature of socks, or even your meticulously cataloged collection of vintage dust bunnies, can find an appreciative audience.

We provide a robust, user-friendly platform built on the solid foundations of Ruby on Rails, designed to allow individuals to:

*   **Share unique ideas:** Post text, images, videos (via embeds), and rich media content to express your quirks fully.
*   **Discover kindred spirits:** Explore a feed populated by fellow enthusiasts of the unconventional.
*   **Engage meaningfully:** Comment, react, and discuss the quirks that captivate your imagination.
*   **Cultivate a digital portfolio:** Your profile becomes a gallery of your distinctive contributions.

In a world often pushing for conformity, QuirkStream stands as a vibrant ode to individualism, fostering a community where being "different" is celebrated as the highest form of creativity.

### The Philosophy Behind the Quirk

Our core philosophy is simple yet profound:
1.  **Embrace Individuality:** Every person harbors a unique perspective or passion. QuirkStream is the stage for these hidden gems.
2.  **Foster Creativity:** By providing a judgment-free zone, we aim to ignite and sustain creative expression in all its forms.
3.  **Encourage Connection:** Shared interests, no matter how obscure, build bridges. We facilitate connections between people who "get it."
4.  **Promote Constructive Engagement:** Feedback is crucial for growth. Our platform encourages thoughtful discussion and respectful interaction.
5.  **Simplicity & Delight:** While powerful under the hood, the user experience is designed to be intuitive, delightful, and focused on the content.

### Why "5EDXETO"?

The designation "5EDXETO" is an alphanumeric code representing this particular project's unique identifier. It stems from an internal naming convention, potentially signifying its origin within a specific educational program, a developmental sprint, or an internal hackathon project. It acts as a concise, memorable, and slightly enigmatic marker that distinguishes this iteration of QuirkStream, adding to its unique branding and narrative. Think of it as a subtle nod to its genesis, a whispered secret in the code, and a badge of honor for its distinct path.

### Technology Stack

QuirkStream is proudly built upon a modern, robust, and scalable technology stack:

*   **Backend:** Ruby on Rails 7.1.x
*   **Programming Language:** Ruby 3.2.x
*   **Database:** PostgreSQL 15.x
*   **Frontend Framework:** Hotwire (Stimulus.js for reactivity, Turbo for speed)
*   **Styling:** SCSS with a custom utility-first approach (potentially migrating to TailwindCSS)
*   **Rich Text Editor:** ActionText (built into Rails)
*   **File Uploads:** Active Storage (integrated with AWS S3 for production)
*   **Authentication:** Devise
*   **Background Jobs:** Sidekiq (with Redis)
*   **Real-time Features:** ActionCable
*   **Testing:** RSpec, FactoryBot, Faker, Capybara
*   **Deployment (Production):** Heroku (for quick demos) / AWS EC2 with Capistrano (for dedicated instances)
*   **Code Quality:** RuboCop

This combination offers an exceptional developer experience, high productivity, and a performant, scalable application ready for the demands of a growing quirky community.

## Key Features

QuirkStream - 5EDXETO is packed with features designed to make sharing and discovering unique content a breeze:

### User Authentication & Profile Management

*   **Secure Sign-up/Login:** Robust authentication powered by Devise, supporting email/password.
*   **User Profiles:** Highly customizable profiles allowing users to showcase their bio, contact links, and a curated list of their favorite quirks.
*   **Follower/Following System:** Connect with other quirky individuals, follow their streams, and build your network.
*   **Personalized Feeds:** A dynamic home feed displaying quirks from users you follow and algorithmically suggested content based on your interests.

### Quirk Creation & Management

*   **Intuitive Quirk Editor:** Utilize Rails' ActionText for a rich, what-you-see-is-what-you-get (WYSIWYG) editing experience, supporting text formatting, links, images, and embedded media.
*   **Media Uploads:** Seamless integration with Active Storage for uploading images and other files directly to your quirks (stored on AWS S3 in production).
*   **Tagging & Categorization:** Organize your quirks with descriptive tags and categories, making them easily discoverable.
*   **Drafts & Publishing:** Save your quirks as drafts to polish later, and publish them when they're ready for the world.
*   **Editing & Deletion:** Full control over your published quirks with easy editing and deletion options.

### Discovery & Exploration

*   **Search Functionality:** Powerful search capabilities to find quirks by keywords, tags, or users.
*   **Trending Quirks:** A dynamic section showcasing the most popular and engaging quirks over various timeframes.
*   **New Quirks Stream:** Discover the latest contributions as they are posted.
*   **Curated Collections:** The QuirkStream team (or community moderators in the future) can curate thematic collections of quirks to highlight exceptional content.

### Rich Interaction & Community Building

*   **Likes/Reactions:** Express your appreciation for quirks with a simple "like" or custom reactions (e.g., "Mind Blown," "Delightful Oddity").
*   **Commenting & Replies:** Engage in threaded discussions under each quirk, fostering deeper conversations.
*   **Bookmarks/Favorites:** Save quirks you love for quick access later in your personal collection.
*   **Sharing:** Easily share quirks with friends on other platforms.

### Real-time Notifications

*   **Instant Updates:** Receive real-time notifications (powered by ActionCable) for new likes, comments, replies, and followers.
*   **Email Digests (Future):** Opt-in to receive email summaries of activity on your quirks or from users you follow.

### Administrative Tools (Future)

*   **Content Moderation:** Tools for reporting and managing inappropriate content, ensuring a safe and positive environment.
*   **User Management:** Basic capabilities for administrators to manage user accounts.

### Responsive Design

*   **Mobile-First Approach:** QuirkStream is designed to look great and perform flawlessly across all devices, from desktops to smartphones.

## Installation Guide

To get QuirkStream - 5EDXETO up and running on your local development machine, please follow these detailed instructions.

### Prerequisites

Before you begin, ensure you have the following software installed on your system:

*   **Ruby:** Version 3.2.x (Recommended: Use `rbenv` or `RVM` for managing Ruby versions)
    *   Install `rbenv`: `brew install rbenv ruby-build` (macOS) or follow instructions for your OS.
    *   Install Ruby 3.2.2: `rbenv install 3.2.2`
    *   Set global Ruby version: `rbenv global 3.2.2`
*   **Bundler:** The Ruby gem dependency manager.
    *   `gem install bundler`
*   **Rails:** Version 7.1.x
    *   `gem install rails -v 7.1.3`
*   **PostgreSQL:** Version 15.x (Our primary database)
    *   Install on macOS: `brew install postgresql`
    *   Start PostgreSQL: `brew services start postgresql`
    *   Install on Ubuntu/Debian: `sudo apt-get update && sudo apt-get install postgresql postgresql-contrib`
    *   Set up a PostgreSQL user for your system if you haven't: `createuser --postgresql-user-your_username -s` (e.g., `createuser -s -r your_username`)
*   **Node.js:** Latest LTS version (Required for JavaScript asset compilation via `esbuild`)
    *   Install using `nvm` (recommended): `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash` then `nvm install --lts`
*   **Yarn:** JavaScript package manager (Required for `webpack` and `esbuild` dependency management)
    *   Install on macOS: `brew install yarn`
    *   Install on Ubuntu/Debian: `sudo apt install yarn`
*   **Redis:** Version 6.x or newer (Required for Sidekiq and ActionCable)
    *   Install on macOS: `brew install redis`
    *   Start Redis: `brew services start redis`
    *   Install on Ubuntu/Debian: `sudo apt-get install redis-server`

### Step-by-Step Setup

1.  **Clone the Repository:**
    Start by cloning the QuirkStream - 5EDXETO repository to your local machine:
    ```bash
    git clone https://github.com/your-username/quirkstream-5edxeto.git
    cd quirkstream-5edxeto
    ```

2.  **Install Ruby Gems:**
    Install all the required Ruby gems using Bundler:
    ```bash
    bundle install
    ```
    *   *Troubleshooting:* If you encounter issues, especially with `pg` gem, ensure PostgreSQL headers are installed. You might need `gem install pg -- --with-pg-config=/usr/local/opt/libpq/bin/pg_config` (macOS Homebrew path).

3.  **Install JavaScript Dependencies:**
    Install the Node.js packages required for frontend assets:
    ```bash
    yarn install
    ```

4.  **Database Setup:**
    Create the database and run migrations to set up the schema:
    ```bash
    rails db:create
    rails db:migrate
    ```
    If you wish to populate your development database with some initial sample data (e.g., users, quirks), you can run the seed file:
    ```bash
    rails db:seed
    ```

### Environment Variables

QuirkStream uses environment variables for sensitive configurations (e.g., API keys, secret keys, AWS credentials). We use the `dotenv-rails` gem for local development.

1.  **Create `.env` file:**
    Copy the example environment file to create your local `.env` file:
    ```bash
    cp .env.example .env
    ```

2.  **Edit `.env`:**
    Open the newly created `.env` file and fill in the necessary values. At a minimum, you'll need:
    *   `RAILS_MASTER_KEY`: This is crucial for decrypting `config/credentials.yml.enc`. You can generate one with `rails secret`. For development, `rails credentials:edit` will generate one for you if it doesn't exist and add it to `.env`.
    *   `DATABASE_URL`: Typically, for local PostgreSQL, this defaults to `postgres://localhost/quirkstream_development` and is often handled by Rails, but explicitly setting it can be good practice.
    *   `REDIS_URL`: For Sidekiq and ActionCable. Defaults to `redis://localhost:6379/1` but verify your local Redis setup.
    *   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME`: If you plan to test Active Storage with S3 locally (highly recommended for production parity), you'll need these. Otherwise, Active Storage defaults to `:local` storage in development.

    Example `.env` snippet:
    ```
    RAILS_MASTER_KEY=your_generated_rails_master_key_here
    REDIS_URL=redis://localhost:6379/1
    # AWS S3 for Active Storage (optional for development, required for production)
    # AWS_ACCESS_KEY_ID=YOUR_AWS_ACCESS_KEY
    # AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET_KEY
    # AWS_REGION=us-east-1
    # AWS_BUCKET_NAME=your-quirkstream-bucket
    ```

### Running the Application

1.  **Start the Rails Server:**
    ```bash
    rails s
    ```
    The application should now be accessible in your web browser at `http://localhost:3000`.

2.  **Start the JavaScript Build Process (for development):**
    Rails 7 uses `esbuild` for JavaScript bundling. In development, it needs to be run in a separate terminal:
    ```bash
    ./bin/dev
    ```
    This command typically starts both `rails s` and `esbuild` processes concurrently, making development seamless. If you started `rails s` separately, ensure `esbuild` is also running via this script or directly:
    ```bash
    yarn build --watch
    ```

### Running Tests

It's highly recommended to run tests regularly during development.
```bash
bundle exec rspec
```
For specific tests:
```bash
bundle exec rspec spec/models/quirk_spec.rb
```

### Running Background Workers (Optional)

If you have features that rely on background jobs (e.g., sending emails, processing images asynchronously), you'll need to run Sidekiq:

1.  Ensure Redis is running (`brew services start redis`).
2.  In a *separate terminal window*, start the Sidekiq worker:
    ```bash
    bundle exec sidekiq
    ```
    You can access the Sidekiq Web UI at `http://localhost:3000/sidekiq` (if configured in `config/routes.rb`).

## Usage

Once QuirkStream - 5EDXETO is successfully installed and running, dive into the whimsical world of quirks!

### Registering an Account

1.  Navigate to `http://localhost:3000` in your browser.
2.  Click on the "Sign Up" or "Register" link.
3.  Fill in your desired username, email address, and password.
4.  Confirm your email if necessary (a link will be sent to your console in development if using `letter_opener_web` or a similar tool).

### Creating Your First Quirk

1.  Log in to your newly created account.
2.  Look for a "Create Quirk" or "New Quirk" button (typically in the navigation bar or on your profile).
3.  Enter a compelling title that captures the essence of your quirk.
4.  Use the rich text editor to compose your content. Feel free to embed images, links, or even videos from external platforms.
5.  Add relevant tags to help others discover your quirk.
6.  Click "Publish" to share your creation with the QuirkStream community!

### Exploring the Stream

*   **Home Feed:** After logging in, you'll see a personalized feed of quirks from users you follow and recommended content.
*   **Explore Tab:** Discover new and trending quirks, browse by category, or use the search bar to find something specific.
*   **User Profiles:** Click on any username to view their profile, see their published quirks, and follow them.

### Interacting with Other Quirks

*   **Like/React:** Show your appreciation for a quirk by clicking the "Like" button or any available reaction icons.
*   **Comment:** Share your thoughts, ask questions, or provide constructive feedback in the comment section.
*   **Bookmark:** Save interesting quirks to your personal collection for future reference.
*   **Share:** Spread the quirkiness by sharing content with friends outside the platform.

## Technologies Used

This project leverages a powerful combination of technologies to deliver a modern, scalable, and delightful user experience:

*   **Ruby on Rails (7.1.3):** The full-stack framework powering the entire application, known for its convention-over-configuration philosophy, productivity, and robust ecosystem.
*   **Ruby (3.2.2):** The elegant and dynamic object-oriented programming language at the heart of Rails.
*   **PostgreSQL (15.x):** A highly stable, feature-rich, and performant open-source relational database system.
*   **Hotwire (Turbo, Stimulus.js):** A modern approach to building fast, engaging web applications with minimal JavaScript, leveraging HTML over the wire.
    *   **Turbo:** Speeds up navigation and form submissions, enabling single-page application experiences without complex client-side routing.
    *   **Stimulus.js:** A modest JavaScript framework for adding light interactivity to HTML, perfectly complementing Rails.
*   **ActionText:** Rails' built-in rich text editor, providing a robust WYSIWYG experience for content creation.
*   **Active Storage:** Rails' solution for managing file uploads to cloud storage services like AWS S3.
*   **Devise:** A flexible authentication solution for Rails, handling user registration, login, password resets, and more.
*   **Sidekiq:** An efficient background processing framework for Ruby, used with Redis, enabling asynchronous tasks like email sending, image processing, and notifications.
*   **ActionCable:** Rails' framework for WebSockets, enabling real-time features such as live notifications.
*   **SCSS (Sass):** A powerful CSS preprocessor that adds features like variables, nesting, and mixins for more maintainable stylesheets.
*   **RSpec:** A behavior-driven development (BDD) framework for writing highly expressive and readable tests.
*   **FactoryBot:** A library for creating test data (factories) for Ruby objects, simplifying the setup of complex test scenarios.
*   **Faker:** A gem for generating realistic-looking fake data (names, emails, content) for development and testing.
*   **Capybara:** An acceptance test framework for web applications, allowing us to simulate user interactions in a browser.
*   **RuboCop:** A static code analyzer (linter) that enforces Ruby style guides and best practices, ensuring consistent and high-quality code.
*   **dotenv-rails:** Manages environment variables for local development, keeping sensitive information out of the codebase.

## Project Structure

Understanding the project's directory structure is key to navigating the codebase:

```
quirkstream-5edxeto/
├── app/                      # Core application logic
│   ├── assets/               # Stylesheets, JavaScript, images
│   ├── channels/             # ActionCable WebSocket channels
│   ├── controllers/          # Handles requests, interacts with models/views
│   │   ├── concerns/         # Shared controller logic
│   │   └── application_controller.rb
│   ├── helpers/              # View-specific utility methods
│   ├── javascript/           # Stimulus controllers, application-specific JS
│   ├── jobs/                 # Active Job definitions (for Sidekiq)
│   ├── mailers/              # Handles sending emails
│   ├── models/               # Application data models, business logic
│   │   └── concerns/         # Shared model logic
│   ├── views/                # ERB templates for rendering HTML
│   └── views/layouts/        # Application layout templates
├── bin/                      # Executable scripts (e.g., rails, setup, dev)
├── config/                   # Application configuration files
│   ├── environments/         # Environment-specific settings (development, production, test)
│   ├── initializers/         # Code to run on Rails startup
│   ├── locakes/              # Localization files
│   ├── routes.rb             # Defines URL routes
│   └── database.yml          # Database connection settings
├── db/                       # Database related files
│   ├── migrate/              # Database migration files
│   ├── schema.rb             # Current database schema
│   └── seeds.rb              # Seed data for the database
├── lib/                      # Custom libraries, rake tasks, etc.
├── log/                      # Application log files
├── public/                   # Static files served directly (images, robots.txt)
├── storage/                  # Active Storage local storage (development/test)
├── test/                     # Minitest tests (though we primarily use RSpec)
├── tmp/                      # Temporary files (cache, sockets, PIDs)
├── vendor/                   # Third-party code (rarely used in modern Rails)
├── .env.example              # Example environment variables file
├── .gitignore                # Files/directories to ignore in Git
├── Gemfile                   # Ruby gem dependencies
├── Gemfile.lock              # Exact versions of installed gems
├── package.json              # Node.js package dependencies
├── README.md                 # This file!
└── Rakefile                  # Rake tasks
```

## Testing

Quality is paramount at QuirkStream. We maintain a strong commitment to testing to ensure reliability, prevent regressions, and facilitate future development.

*   **RSpec:** Our primary testing framework for unit, integration, and feature tests.
*   **FactoryBot:** Used for creating test data, making test setup concise and reusable.
*   **Faker:** Populates factories with realistic, randomized data.
*   **Capybara:** For simulating user interactions in browser-like environments, enabling robust feature testing.

To run the entire test suite:
```bash
bundle exec rspec
```

We aim for high test coverage and enforce code quality checks (RuboCop) in our CI/CD pipeline. Before submitting any contributions, please ensure your changes are accompanied by relevant tests and that all existing tests pass.

## Future Enhancements / Roadmap

QuirkStream - 5EDXETO is continually evolving. Here are some exciting features and improvements on our roadmap:

*   **Public API:** Allow third-party applications to interact with QuirkStream data and functionality programmatically.
*   **Enhanced Discovery Algorithms:** Implement more sophisticated recommendation engines to connect users with quirks they'll truly love.
*   **Live Creative Sessions:** Explore integrating live streaming capabilities for users to share their creative process in real-time.
*   **User Challenges & Contests:** Introduce themed challenges to spark creativity and engagement within the community.
*   **Monetization Strategies:** Investigate non-intrusive ways to support the platform, such as premium user profiles, a curated marketplace for quirky creations, or community-driven funding.
*   **Internationalization (I18n):** Support multiple languages to expand QuirkStream's global reach.
*   **Advanced Moderation Tools:** Empower community moderators with more granular control and automated tools to ensure a safe and positive environment.
*   **User Analytics & Insights:** Provide creators with dashboards displaying engagement metrics for their quirks.
*   **Dark Mode:** Offer a user-toggleable dark mode for an alternative viewing experience.
*   **Progressive Web App (PWA) Capabilities:** Enhance the mobile experience with offline access and "add to home screen" functionality.

## Contributing

We wholeheartedly welcome contributions from the community! Whether it's a bug report, a feature request, a code fix, or a fresh new idea, your input is invaluable in making QuirkStream - 5EDXETO even better.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `quirkstream-5edxeto` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your-username/quirkstream-5edxeto.git
    cd quirkstream-5edxeto
    ```
3.  **Create a New Branch:** Always create a new branch for your changes. Use a descriptive name (e.g., `feature/add-dark-mode`, `fix/login-bug`):
    ```bash
    git checkout -b feature/your-awesome-feature
    ```
4.  **Make Your Changes:** Implement your bug fix or new feature.
    *   Ensure your code adheres to the existing style and conventions.
    *   **Write Tests:** New features or bug fixes should always be accompanied by relevant tests to ensure functionality and prevent regressions.
    *   **Run Tests:** Before committing, make sure all tests pass (`bundle exec rspec`).
    *   **Run RuboCop:** Check for code style compliance (`bundle exec rubocop`).
5.  **Commit Your Changes:** Write clear, concise commit messages that explain the purpose of your changes:
    ```bash
    git commit -m "feat: Add new awesome feature with tests"
    ```
6.  **Push to Your Fork:** Push your new branch to your forked repository on GitHub:
    ```bash
    git push origin feature/your-awesome-feature
    ```
7.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub.
    *   Click on the "Compare & pull request" button.
    *   Provide a detailed description of your changes in the PR description, referencing any relevant issues.
    *   Ensure your PR targets the `main` branch of the original `quirkstream-5edxeto` repository.
    *   Our maintainers will review your PR, provide feedback, and merge it if approved.

### Reporting Bugs & Suggesting Features

*   **Bugs:** If you find a bug, please open an issue on GitHub. Provide a clear and concise description of the bug, steps to reproduce it, expected behavior, and your environment (OS, browser, Ruby/Rails versions).
*   **Feature Requests:** Have a brilliant idea for QuirkStream? Open an issue and describe your proposed feature, its potential benefits, and how you envision it working.

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, please review and adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). We expect all contributors to follow these guidelines in all project interactions.

## License

QuirkStream - 5EDXETO is released under the [MIT License](LICENSE). This means you are free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the conditions outlined in the license.

## Acknowledgements

We extend our sincere gratitude to:

*   The entire Ruby on Rails community for building and maintaining such an incredible framework.
*   The creators and maintainers of all the open-source gems and libraries that make QuirkStream possible.
*   Our amazing team and early testers who provided invaluable feedback and support during development.
*   The "5EDXETO" academic program/cohort for fostering an environment where such projects can thrive and providing the initial impetus for this unique platform.
*   And, of course, to you, for exploring the wonderfully quirky world of QuirkStream!