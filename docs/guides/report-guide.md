# Waste Report API: submit and manage waste reports (Feature 18)

## Who this tutorial is for

## What you will learn

## Before you start

### Prerequisites

### Key terms

## Step 1: Start the Location Reporting Service locally

## Step 2: Check that the service is healthy (`GET /healthz`)

## Step 3: Get an access token

### Roles and what each role can do

### Getting a token for local development

## Step 4: Submit your first waste report (`POST /reports`)

### Required fields

### Optional fields

### Reading the response

## Step 5: List and filter reports (`GET /reports`)

### Filtering by area, amount, type and status

### Reading the next page

## Step 6: Read one report (`GET /reports/{report_id}`)

## Step 7: Update a report (`PATCH /reports/{report_id}`)

### Who may change which fields

### Avoiding lost updates with `ETag` and `If-Match`

## Step 8: Understand error responses (Problem Details)

## Why you may get a 404: district isolation

## Retrying safely after a network failure

## What happens next: from a report to the map

## Troubleshooting

## Reference

### OpenAPI contract

### Related features and decisions
