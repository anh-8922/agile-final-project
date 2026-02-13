---
name: User Story
about: Create a user story for the product catalog
title: "[USER STORY] "
labels: ""
assignees: ""
---

## User Story

**As a** product manager  
**I need** the ability to create a new product in the catalog  
**So that** customers can view and purchase newly added products  

---

## Acceptance Criteria

```gherkin
Feature: Create Product

Scenario: Successfully create a new product
  Given the product catalog service is running
  And I have valid product details including name, description, price, and category
  When I submit a request to create the product
  Then the product should be saved in the catalog database
  And a unique product ID should be generated
  And the system should return a success response with status code 201

Scenario: Attempt to create a product with missing required fields
  Given the product catalog service is running
  When I submit a request with missing required product details
  Then the system should return an error response
  And the product should not be created
  
