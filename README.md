# VolunteerHub: the Teen Volunteer App

A full-stack community service matching platform connecting high school volunteers with local service opportunities.

_Recognized with a Certificate of Commendation in the 2024 Congressional App Challenge (TX-37)._

https://github.com/user-attachments/assets/d2a1d599-de43-4dcb-84b1-ea1afa51bb7a

## App Overview

Welcome to VolunteerHub! This platform is created for teens, by teens (but is open to anyone) for everyone who wants to make a positive impact through volunteering, or is just looking for something to do, perhaps even to *meet certain requirements* (N(J)HS, Sponsored Hours, Volunteering Requirements, etc.)! Our firsthand experiences with various volunteering opportunities have inspired us to develop an improved application that goes beyond what's already out there. Our goal is to make volunteering more accessible, engaging, and rewarding for everyone!!!

## Purpose

Our Volunteer App aims to connect volunteers with meaningful opportunities, making it easier to find, track, and enjoy volunteering experiences. We believe that volunteering should be a fulfilling and motivating activity, and that is exactly what we've set out and aim to do and make possible: our app is designed to support and enhance _your journey_ as a volunteer. Specifically, we have three main goals:
1. **_Provide everyone the opportunities to serve their community_.** Make volunteering more accessible for everyone -- local opportunities should be easy to find and organize.
2. **_Don't let hard work go unrecognized_.** We want to provide a comprehensive and user-friendly tool for tracking and managing volunteering activities.
3. **_Inspire people to have fun with service_.** Foster a sense of community and motivation among volunteers through fun and rewarding features.

## Features

### Personalized Profile
- Create and customize your own profile.
- Showcase your volunteering interests, skills, and achievements.

### Eligibility Check
- Check your eligibility for various awards, achievements, and positions.
- Stay informed about the requirements and criteria for different opportunities.

### Discover Opportunities
- Find organizations that offer volunteering opportunities matching your interests.
- Explore a wide range of opportunities in your community and beyond! 

### Log and Track Hours
- Easily log your volunteering hours.
- Track your progress over time and see your impact.
- Go back in time to see past hours logged and recurring opportunities that may take place. 

### Fun and Motivating Aspects
- Earn points, set goals, and unlock achievements as you volunteer.
- Stay motivated with built-in gamification elements that make volunteering fun and rewarding (that's what we're all here for ;D)!!! 

## Tech Stack

| Frontend | Backend |
| --- | --- |
| HTML5, CSS3, Vanilla JavaScript (`index.html`, `home.html`, `about.html`, `login.html`, `match.html`) | • **Search & Matching:** JavaScript (`match.js`) integrated with the Google Custom Search API and Python filtering logic (`match.py`) to query and rank opportunities by location, experience level, and cause category.<br>• **Database:** Relational SQL schema (`backend.sql`) structured to store volunteer accounts, preferences, and logged service hours. |

## Local Setup

1. **Clone the repository:** `git clone https://github.com/SahanaMango/VolunteerHub.git && cd VolunteerHub`
2. **Initialize the database:** Load `backend/backend.sql` into a local SQL environment to set up user & opportunity tables.
3. **Run the application:** Open `frontend/index.html` in a browser (or via Live Server) and run `python backend/match.py` for backend processing.


## Get Started

Ready to start your volunteering journey? Sign up today and join our community of dedicated volunteers. Together, we can make a positive impact and create a better world.

# Thank You!!!
## Sincerely from the VolunteerHub Team
### AKA Adya & Sahana
#### Let's go for it! :D
