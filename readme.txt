LitAssist Application Documentation
Version: 1.0

Authors: Gemini

Date: September 19, 2025

Table of Contents
Introduction

Getting Started

Core Concepts: The Offline-First Architecture

Feature Explainer

Dashboard

Matter Management

Calendar & Limitation

Evidence & Documents

Hearing Preparation

Hearing Day

Orders & Compliance

Drafting Tools

Research & Notes

Time & Billing

Offline Usage Guide: A Courtroom Scenario

Technical Overview

1. Introduction
LitAssist is a comprehensive, single-file litigation management web application designed specifically for lawyers. Its primary advantage is its offline-first architecture. This means that after visiting the application once with an internet connection, it becomes fully functional without one. Whether you are in a courtroom with no Wi-Fi, in chambers, or travelling, you have complete access to your case data.

All data you create or modify is saved locally within your browser. When your internet connection is restored, the application automatically detects it and simulates syncing your offline work to a central cloud server.

2. Getting Started
LitAssist is designed for simplicity. As it's a self-contained single file, there's no complex installation process.

Save the File: Download the litigation_app.html file to your computer.

Open in Browser: Open the file using a modern web browser like Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari.

First Load (Online): The first time you open the app, it will register its "Service Worker." This is a crucial step that enables the offline capabilities.

Ready for Offline Use: That's it. You can now disconnect from the internet, and the application will continue to work seamlessly.

3. Core Concepts: The Offline-First Architecture
The magic behind LitAssist lies in two key browser technologies:

Service Worker: Think of this as a background assistant for the application. When you first load LitAssist, the Service Worker script is installed. It caches the entire application shell (the HTML, CSS, and JavaScript). When you try to open the app without an internet connection, the Service Worker intercepts the request and serves the cached version, allowing the app to load instantly.

IndexedDB: This is a powerful database built directly into your web browser. It's much more capable than simple cookies or local storage. LitAssist creates a database named LitAssistDB_v1 within your browser to store all your data—matters, calendar events, documents, notes, etc. Every piece of information you add or change is written to this local database, ensuring it's always available, online or off.

Auto-Sync Mechanism:

When you perform actions that require syncing (like adding a new matter or a time log), the app adds an entry to a special sync-queue table in the local IndexedDB.

The application constantly monitors the network status.

As soon as an internet connection is detected, a function runs to process all items in the sync-queue. In this demonstration version, it simulates a sync and clears the queue. In a full-scale application, this function would send the data to a secure cloud backend.

4. Feature Explainer
LitAssist is organized into 10 intuitive modules, accessible from the sidebar.

Dashboard
The Dashboard is your home screen, providing an at-a-glance overview of your most critical information.

Upcoming Hearings & Deadlines: This widget displays your next five calendar events, sorted by date, so you never miss an important deadline.

Recent Matters: This shows the last five matters you've worked on, allowing you to quickly jump back into your most active cases.

Matter Management
This is the core of the application where you manage your cases.

Offline Matter Creation: Add a new case with details like court, case number, parties, opponent counsel, and current stage.

Local Search & Filter: The search bar allows you to instantly find matters by name, court, or tags, with results filtered in real-time from the local database.

Offline Tagging: Add comma-separated tags (e.g., urgent, high court, arbitration) to categorize and quickly identify matters.

View/Edit: Click the "View/Edit" button on any matter to open a modal and update its details.

Calendar & Limitation
Manage your professional schedule without relying on an internet-based calendar.

Offline Calendar: Add and view all upcoming hearing dates, filing deadlines, client meetings, and compliance tasks. All events are stored and accessible locally.

Limitation Calculator: A handy utility to compute limitation periods. Enter a start date and a number of days to quickly calculate the corresponding end date, crucial for filing deadlines.

Notifications (Conceptual): In a full version, this would integrate with the browser's/OS's notification system to provide local reminders for events.

Evidence & Documents
A local repository for your case-related files.

Local Evidence Repository: Upload PDFs, scanned documents, images, and other files. The files are stored as binary data (Blobs) within the browser's IndexedDB, making them available offline.

Matter Linking: Associate each document with a specific matter for organized record-keeping.

Exhibit & Bates Numbering: Add exhibit numbers (e.g., P-1, D-2) to documents for easy reference during hearings.

Hearing Preparation
Consolidate all your preparation materials for a specific hearing.

Hearing Notebook: Select a matter and access a dedicated notebook. Use it to structure your notes on facts, issues, reliefs sought, and key authorities. Notes are saved automatically.

Authorities Library: Save key judgments and legal authorities locally. Add details like citation, parties, and a headnote for quick reference.

Hearing Day
Tools designed for the day of the hearing.

Cached Cause List: When online, you can copy-paste the day's cause list into a text area and save it. This text is then cached locally, so you can access and review it in the courtroom without internet.

Live Note-Taking: Select a matter and start taking live notes during a hearing. The app automatically timestamps and saves your notes as you type.

Orders & Compliance
Track post-hearing actions and orders.

Offline Order Viewing: View any document marked as an 'Order' for a selected matter.

Compliance Task Tracking: This section cross-references the Calendar, showing all events for a selected matter that are marked as 'Compliance', so you can easily track required actions.

Drafting Tools
An offline-ready text editor with helpful legal shortcuts.

Template Library: Insert predefined templates for common legal documents like a "Written Statement" or "Plaint" directly into the editor.

Auto-Fill Fields: Select a matter from the dropdown, and click "Auto-Fill." The tool will automatically replace placeholders like [CLIENT_NAME] or [COURT_NAME] in your draft with the actual data from the selected matter.

Research & Notes
Your personal, offline legal knowledge base.

Local Research Notebook: Create and save general legal notes, research points, ideas, and citations that aren't tied to a specific matter. All notes are searchable and editable offline.

Time & Billing
Capture billable hours accurately, no matter where you are.

Offline Timers: Select a matter and start a live timer. The timer runs in the browser, and you can stop it to automatically create a time log entry.

Manual Time Entry: Manually add time logs for work done previously, specifying the date, duration in minutes, and a description of the work.

Invoice Drafts (Conceptual): All time logs are saved locally, ready to be synced and used for generating invoices when you are back online.

5. Offline Usage Guide: A Courtroom Scenario
Here’s how a lawyer would use LitAssist on a typical hearing day:

Morning (At Home, Online): The lawyer opens LitAssist. They check the Dashboard for the day's hearings. They navigate to the court's website, copy the cause list, and paste it into the "Hearing Day" module to cache it. The app is now ready.

In Court (Offline): The lawyer opens their laptop. LitAssist loads instantly from the cache, no internet needed.

Waiting for Turn: They open the cached Cause List to see where their matter is listed.

Preparation: They navigate to Hearing Preparation, select the relevant matter, and review their hearing notebook and saved authorities.

During the Hearing: They switch to Hearing Day and use the Live Note-Taking feature to capture the proceedings.

After the Hearing: The judge passes an order and gives a compliance deadline. The lawyer opens the Calendar module, adds a new 'Compliance' event for the given deadline, and links it to the matter.

Client Update: While waiting for the order copy, they go to Client Communication, draft a quick update for the client about the hearing's outcome, and queue it in the outbox.

Back in Office (Online): The lawyer opens LitAssist. The app detects the internet connection. The status indicator turns green, and a toast notification confirms that the new calendar event and the queued client update have been "synced."

6. Technical Overview
Frontend: The entire application is built with vanilla HTML, CSS, and JavaScript. No external frameworks are used, ensuring it is lightweight and fast.

Database: IndexedDB is used for all client-side storage.

Offline Capability: A Service Worker is used for caching the application shell and enabling offline access.

Modularity: The JavaScript code is organized into functions for each feature (render_matters, render_calendar, etc.) for better maintainability.