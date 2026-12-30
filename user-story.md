---
name: User Story
about: Template for creating user stories
title: ''
labels: ''
assignees: ''
---

**As a** catalog manager
**I need** to create a product in the catalog
**So that** customers can find and buy it

### Details and Assumptions
* Each product has a name, a description and a price
* Only catalog managers can create products

### Acceptance Criteria

```gherkin
Given I have the details of a new product
When I submit the product to the catalog
Then the product is saved and I can see it in the catalog
```
