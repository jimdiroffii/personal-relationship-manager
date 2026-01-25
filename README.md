# Personal Relationship Manager (PRM)

A PRM is a tool to help you manage the connections in your personal life. Unlike a sales CRM, which focuses on closing deals, PRM focuses on deepening relationships, remembering details, and keeping in touch with the people who matter most.

## Platform

PRM is built on **Laravel 12** using **Livewire** for a reactive frontend.

It is designed to be **Local-First and Self-Hostable**. You can host the application in your own environment (VPS, Home Lab, Raspberry Pi). Own your software and your data.

## Status: Pre-Alpha

**Current Version:** `v0.0.1-dev`

PRM is currently in the **pre-alpha** stage. The goal of this phase is to build a Minimum Viable Product (MVP) to validate the architecture and core data structure.

**Alpha Release Goals:**
To be ready for the `v0.1.0` Alpha release, the application must be able to:
- [ ] Self-host directly on a server or via Docker Compose.
- [ ] Allow user registration and authentication.
- [ ] Create and store contacts with UUIDs.
- [ ] Store basic details: Birthday, Relationship Frequency, and Notes.
- [ ] Display an "Upcoming Birthdays" widget on the dashboard.
- [ ] Pass a basic suite of automated feature tests.

## Installation (Dev)

You may need to run the [Laravel Setup Script](https://github.com/jimdiroffii/laravel-setup-script.git), or follow the [Laravel Installation](https://laravel.com/docs/12.x/installation) steps, to ensure you have all necessary prerequisites and dependencies (PHP, Composer, Node, Laravel, etc.).

To get started with development:

```bash
# Clone the repo
git clone [https://github.com/jimdiroffii/personal-relationship-manager.git](https://github.com/jimdiroffii/personal-relationship-manager.git)
cd personal-relationship-manager

# Install Dependencies
composer install
npm install && npm run build

# Setup Environment
cp .env.example .env
php artisan key:generate

# Setup Database (SQLite by default)
touch database/database.sqlite
php artisan migrate

# Run
composer run dev
```
## Alpha v0.0.1 Todo List

This list tracks the incremental steps required to reach the Alpha milestone.

### Infrastructure & Setup
- [x] Install Laravel 12 & Livewire Starter Kit
- [ ] Configure `docker-compose.yml`
- [ ] Set up GitHub Actions for running tests on push

### Database & Models
- [ ] Create `contacts` migration
    - *Must use UUIDs as primary keys*
    - *Fields: name, frequency_days, last_contacted_at, birthday, notes*
- [ ] Create `Contact` Model
    - *Implement `HasUuids` trait*
    - *Define cast for `birthday` and `last_contacted_at`*
- [ ] Create Model Factories and Seeders for dummy data

### Frontend (Livewire)
- [ ] **Dashboard:**
    - [ ] Create "Upcoming Birthdays" widget (Top 5 approaching dates)
    - [ ] Create "Overdue Contacts" widget (Simple list based on `frequency_days`)
- [ ] **Contact Management:**
    - [ ] Build "Add Contact" Modal/Form
    - [ ] Build "All Contacts" Index View (Searchable table)
    - [ ] Build "Single Contact" View (Show notes and details)

### Testing
- [ ] Write Feature Test: `UserCanCreateContact`
- [ ] Write Feature Test: `DashboardShowsUpcomingBirthdays`
- [ ] Write Unit Test: `ContactFrequencyLogic`
