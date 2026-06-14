# Project Specification: ConnectRt

## Project Overview

ConnectRt is a networking and opportunity discovery platform designed specifically for Rotaractors.

The platform aims to solve the problem of fragmented communication and limited networking opportunities within the Rotaract ecosystem. Currently, opportunities are often shared across multiple WhatsApp groups, personal contacts, and club-specific channels, making it difficult for members to discover relevant events and connect with like-minded individuals.

ConnectRt acts as a centralized platform where members can:

* Discover events from different Rotaract clubs
* Apply to participate in events
* Connect with members who share similar interests
* Explore clubs and their focus areas
* Receive personalized recommendations based on interests

The platform is not intended to be an event management system. Events are pre-populated within the platform and users only interact with them by discovering and applying.

---

# Core Product Vision

Think of the platform as a combination of:

* LinkedIn Networking
* Event Discovery
* Interest-Based Recommendations

but specifically built for Rotaractors.

The platform should feel modern, social, and community-driven.

---

# Target Users

All users share the same platform experience.

There are no separate dashboards or user types.

During registration, users provide:

* Name
* Email
* Club Name
* Position in Club
* Bio
* Interests

Example positions:

* President
* Vice President
* Secretary
* Treasurer
* Director
* Project Head
* Member

Position is displayed on the profile but does not significantly affect functionality.

---

# Primary User Journey

## Step 1

User registers and selects interests.

Example interests:

* Community Service
* Education
* Environment
* Healthcare
* Technology
* Public Speaking
* Leadership
* Fundraising
* Photography
* Content Creation

---

## Step 2

User lands on the dashboard.

Dashboard contains:

* Recommended Events
* Recommended Connections
* Upcoming Events
* Clubs to Explore

---

## Step 3

User discovers an event.

User can:

* View details
* View host club
* Apply for participation

---

## Step 4

User discovers members with similar interests.

User can:

* View profiles
* Send connection requests
* Build a network

---

# Features

## Feature 1: Authentication

Allow users to:

* Sign Up
* Login
* Logout

Store basic profile information.

---

## Feature 2: User Profiles

Each user profile should contain:

* Profile Picture
* Name
* Position
* Club Name
* Bio
* Interests
* Number of Connections
* Applied Events

Profile should resemble a simplified LinkedIn profile.

---

## Feature 3: Event Discovery

Display all available events.

Event Card should contain:

* Event Title
* Event Description
* Date
* Location
* Hosting Club
* Interest Tags

Users can:

* View Event Details
* Apply to Event

No event creation functionality is required.

Events are pre-seeded into the database.

---

## Feature 4: Event Application System

Users can apply to events.

Applied events should appear in:

"My Events"

Application workflow:

Apply Button → Confirmation → Added to My Events

No approval process required.

---

## Feature 5: Networking System

Users can discover other members.

Member Card should display:

* Profile Picture
* Name
* Club
* Position
* Shared Interests
* Connect Button

Users can send connection requests.

Connections are stored in the database.

---

## Feature 6: Interest-Based Recommendations

This is the platform's primary intelligent feature.

Recommendation logic should not require a machine learning model.

Simple interest matching is sufficient.

Example:

User Interests:

* Environment
* Technology

Event Interests:

* Environment

Result:
Recommend Event

Similarly:

User Interests:

* Environment
* Technology

Other User Interests:

* Environment
* Public Speaking

Result:
Recommend Connection

---

## Feature 7: Club Discovery

Users can browse clubs.

Each club page contains:

* Club Name
* Description
* Focus Areas
* Member Count

Example:

Rotaract Club of Pune

Focus Areas:

* Education
* Environment
* Healthcare

---

# Pages Required

## Authentication

* Login Page
* Signup Page

---

## Dashboard

Contains:

* Welcome Section
* Recommended Events
* Recommended Connections
* Upcoming Events
* Clubs to Explore

---

## Event Listing Page

Displays all events.

Supports:

* Search
* Filter by Interest

---

## Event Details Page

Displays:

* Event Information
* Host Club
* Interest Tags
* Apply Button

---

## Networking Page

Displays:

* Recommended Members
* Search Members
* Connection Requests

---

## Club Discovery Page

Displays:

* Club Cards
* Club Profiles

---

## Profile Page

Displays:

* Personal Information
* Interests
* Connections
* Applied Events

---

# Database Schema

## Users

Fields:

* id
* name
* email
* password
* club_name
* position
* bio
* profile_image
* interests (array)

---

## Events

Fields:

* id
* title
* description
* date
* location
* club_name
* interests (array)

---

## Applications

Fields:

* id
* user_id
* event_id

---

## Connections

Fields:

* id
* sender_id
* receiver_id
* status

Status values:

* Pending
* Accepted

---

# UI Guidelines

Design Style:

* Modern SaaS
* LinkedIn-inspired
* Professional
* Youth-oriented
* Community-focused

Use:

* Card-based layouts
* Rounded corners
* Clean typography
* Soft shadows
* Blue and purple accent colors

The interface should feel polished enough for a hackathon demo while remaining simple to build.

---

# Important Scope Restrictions

Do NOT build:

* Chat System
* Messaging
* Event Creation
* Event Editing
* Event Approval Workflows
* Club Administration Panels
* Notifications
* Complex AI Models
* Analytics Dashboards
* Payment Systems

The goal is to build a polished networking and event discovery platform, not a complete Rotaract management system.

---

# Success Criteria

A user should be able to:

1. Register and select interests.
2. Receive personalized event recommendations.
3. Apply to events.
4. Discover members with similar interests.
5. Send connection requests.
6. Explore clubs within the Rotaract ecosystem.

If these six actions work smoothly, the MVP is considered complete.
