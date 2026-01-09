# 📘 User Manual  
## JavaFX Rental Management Application

---

## 1. Overview

This application is a **JavaFX desktop application** designed for **managing and renting real estate properties**, including:
- rooms,
- apartments,
- houses.

Visitors can:
- browse available properties,
- filter results,
- view details and images,
- create an account,
- log in,
- book or rent a property.

The application follows an **MVC architecture** and uses a **MySQL database** for data persistence.

---

## 2. Application Launch

After launching the application:
- the main interface is displayed,
- users directly access the **list of available properties**.

No authentication is required for browsing.

---

## 3. Main Screen — Property Listings

The main screen displays:
- a list of registered properties,
- essential information previews (price, description),
- a **dynamic image carousel** for each property.

### Available actions
- browse properties,
- navigate through images,
- open property details.

---

## 4. Property Search & Filtering

The application provides **search and filtering** features to help users find suitable properties.

### Available filters
- **Location / city**
- **Address**
- **Price** (minimum, maximum, or range)

### How to use
1. Enter one or more filter criteria,
2. Launch the search,
3. The list updates automatically with matching results.

---

## 5. Property Details View

When a property is selected:
- a detailed view opens,
- complete information is displayed:
  - description,
  - price,
  - capacity,
  - equipment and rules,
  - images displayed in a carousel.

Users can return to the main list at any time.

---

## 6. User Account Creation

To **book or rent a property**, visitors must **create an account**.

### Steps
1. Open the **Registration** screen,
2. Fill in the required information,
3. Validate the registration.

A confirmation message is displayed upon success.

---

## 7. User Login

After registration, users must log in.

### Steps
1. Open the **Login** screen,
2. Enter credentials (email / password),
3. Validate login.

⚠️ Without authentication, booking or renting is not allowed.

---

## 8. Booking / Renting a Property

Once logged in:
- the **Book / Rent** button becomes available,
- users complete the booking form (dates and required information),
- the application validates input consistency before confirmation.

A valid booking is stored in the database.

---

## 9. Adding a Property (Administration)

The application allows administrators to register new properties through a dedicated form.

### Information required
- address and description,
- price,
- property type,
- capacity,
- images,
- equipment and rules.

All mandatory fields and values are validated before saving.

---

## 10. Image Management

- images are selected from the local file system,
- they are associated with properties,
- displayed using an **interactive image carousel**.

---

## 11. User Experience & Navigation

The demonstration highlights:
- smooth navigation between screens,
- clear and structured UI,
- explicit validation and error messages,
- styling based on **JavaFX CSS**.

---

## 12. Usage Best Practices

- ensure the database connection is configured before launching,
- complete all required fields,
- use reasonably sized images,
- log in before attempting any booking.

---

## 13. Conclusion

This manual presents the usage of a complete JavaFX application demonstrating:
- property management,
- user authentication,
- search and filtering,
- secure booking,
- maintainable software architecture.

---
