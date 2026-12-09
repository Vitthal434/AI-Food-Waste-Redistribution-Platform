# Software Requirements Specification (Simple)

## Food Shelf-Life & NGO Matching Platform

**Version:** 1.0
**Date:** July 14, 2026

---

## 1. Introduction

### 1.1 Purpose

This document describes the requirements for a simple software system that allows restaurants to list cooked food they wish to give away, predicts how long that food remains safe to eat, and shows the listing to NGOs so they can accept it and contact the restaurant directly.

### 1.2 Scope

The system will:

- Register two types of users: **Restaurants** and **NGOs**.
- Allow Restaurants to submit details about cooked food (storage condition, food source type, ambient temperature).
- Predict a **shelf-life** and a **quality rating** for each food entry using the submitted data.
- Show available food listings to NGOs.
- Allow NGOs to accept a listing and contact the restaurant.

**Out of scope:** payments, delivery/route management, and verification of user documents.

---

## 2. User Roles

| Role | Can do |
|------|--------|
| Restaurant | Register, log in, add food listings, view status of own listings |
| NGO | Register, log in, view available listings, accept a listing, contact restaurant |

---

## 3. Functional Requirements

### 3.1 User Registration & Login

- FR-1: The system shall allow a user to register as either a Restaurant or an NGO.
- FR-2: The system shall require basic details at registration: name, phone/email, and address.
- FR-3: The system shall allow registered users to log in using phone/email + OTP or password.

### 3.2 Food Listing (Restaurant)

- FR-4: The system shall allow a Restaurant to create a food listing with:
  - Food name/type
  - Quantity
  - Storage condition (e.g., refrigerated, ambient/room temperature)
  - Food source type (e.g., commercial kitchen, home-style/individual)
  - Ambient temperature at time of listing
- FR-5: The system shall allow a Restaurant to view the status of its own listings (Available / Accepted / Expired).

### 3.3 Shelf-Life Prediction & Rating

- FR-6: The system shall use the storage condition, food source type, and ambient temperature to predict a shelf-life (in hours) for the listed food.
- FR-7: The system shall generate a quality/safety rating for the listing based on the same inputs.
- FR-8: The system shall display the predicted shelf-life and rating alongside each listing.
- FR-9: The system shall automatically mark a listing as "Expired" once its predicted shelf-life has passed.

### 3.4 Viewing & Accepting Listings (NGO)

- FR-10: The system shall show NGOs a list of all currently available food listings, including shelf-life and rating.
- FR-11: The system shall allow an NGO to accept a listing.
- FR-12: Once accepted, the system shall mark the listing as "Accepted" and hide it from other NGOs.
- FR-13: The system shall share the restaurant's contact details with the NGO once a listing is accepted (and vice versa).

---

## 4. Non-Functional Requirements

- NFR-1: The system shall be accessible via a mobile app and/or web interface.
- NFR-2: Shelf-life predictions shall favor caution (underestimate rather than overestimate safe time).
- NFR-3: User data shall be stored securely and contact details shall only be shared after a listing is accepted.
- NFR-4: The system shall respond to listing/accept actions within a few seconds under normal use.

---

## 5. Data Requirements

- **User:** id, name, role (Restaurant/NGO), contact info, address
- **FoodListing:** id, restaurant_id, food_name, quantity, storage_condition, food_source_type, ambient_temperature, predicted_shelf_life, rating, status, created_at
- **Acceptance:** id, listing_id, ngo_id, accepted_at

---

*End of Document*
