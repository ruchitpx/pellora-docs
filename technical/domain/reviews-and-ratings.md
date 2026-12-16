# Reviews and Ratings

## 1. Purpose

This document defines the reviews and ratings domain within Pellora.

Reviews allow customers to share feedback about services they have received. Ratings help other customers evaluate providers and make informed booking decisions.

The reviews and ratings system supports:

- Customer feedback.
- Provider reputation.
- Service quality evaluation.
- Customer decision-making.
- Provider performance insights.
- Platform trust and transparency.

Reviews should be based on genuine booking experiences and managed through controlled backend rules.

## 2. Core Principles

Pellora's review system should follow these principles:

1. **Authenticity:** Reviews should be connected to genuine customer experiences.
2. **Fairness:** Customers should be able to provide honest feedback.
3. **Transparency:** Rating calculations should be understandable.
4. **Privacy:** Personal information should not be unnecessarily exposed.
5. **Moderation:** Abusive, fraudulent, or inappropriate content should be reviewable.
6. **Accountability:** Review changes and moderation actions should be auditable.
7. **Consistency:** Reviews should follow the same rules across web and mobile.

## 3. Review Eligibility

The initial model should allow customers to review bookings that have been completed.

A review should be associated with a specific booking.

### 3.1 Eligibility Conditions

Before accepting a review, the backend should validate:

- Customer is authenticated.
- Booking exists.
- Customer owns the booking.
- Booking belongs to the provider being reviewed.
- Booking has status `completed`.
- Review submission is within the applicable review period.
- Customer has not already submitted a review for the same booking.

Cancelled, requested, confirmed, and no-show bookings should not ordinarily qualify for a review.

### 3.2 One Review Per Booking

The initial recommendation is one customer review per completed booking.

If editing is permitted, the existing review should be updated rather than creating another independent review.

The final review-editing and time-limit policies are not yet finalized.

## 4. Review Structure

A review may contain the following information:

| Field | Description |
|---|---|
| Review ID | Unique review identifier |
| Booking ID | Associated completed booking |
| Customer ID | Author of the review |
| Provider ID | Provider being reviewed |
| Service ID | Service associated with the booking |
| Rating | Numerical rating |
| Review title | Optional short heading |
| Review comment | Optional written feedback |
| Status | Review visibility or moderation status |
| Created at | Submission timestamp |
| Updated at | Last modification timestamp |

The exact database schema is subject to implementation.

The review should preserve the relationship with the original booking even if the provider later changes service details.

## 5. Rating Scale

Pellora may use a five-star rating scale.

| Rating | Meaning |
|---|---|
| 1 | Very poor |
| 2 | Poor |
| 3 | Average |
| 4 | Good |
| 5 | Excellent |

The rating must be validated on the backend.

Only supported rating values should be accepted.

The customer should be able to submit a rating with or without written feedback, depending on the finalized product rules.

## 6. Review Submission Workflow

A typical review submission workflow is:

```mermaid id="7c9p2m"
flowchart TD
    A[Open Completed Booking] --> B[Select Write Review]
    B --> C[Check Review Eligibility]
    C --> D{Eligible?}
    D -->|No| E[Show Restriction]
    D -->|Yes| F[Select Rating]
    F --> G[Enter Optional Comment]
    G --> H[Submit Review]
    H --> I[Backend Validates Review]
    I --> J[Save Review]
    J --> K[Update Rating Aggregates]
    K --> L[Make Review Visible if Approved]
```

The backend must validate eligibility at submission time.

The frontend must not be trusted to enforce one-review-per-booking rules.

## 7. Review Visibility

Not every submitted review must necessarily become publicly visible immediately.

Pellora may support moderation states.

An illustrative status model:

| Status | Description |
|---|---|
| `pending` | Submitted and awaiting review |
| `published` | Visible to permitted users |
| `hidden` | Temporarily not publicly visible |
| `rejected` | Rejected through moderation |
| `removed` | Removed from public display |

These statuses are proposed and are not yet finalized.

The visibility model should distinguish between a review's existence and whether it is displayed publicly.

## 8. Public Review Display

Customers may view reviews on:

- Provider profile pages.
- Service detail pages.
- Search and discovery results.
- Other provider-related sections.

Public review information may include:

- Customer display name or approved anonymous label.
- Rating.
- Written feedback.
- Review date.
- Service name.
- Provider response, if supported.

Private account details, phone numbers, email addresses, and booking addresses must not be exposed.

## 9. Rating Calculation

A provider's average rating may be calculated using published and eligible reviews.

The basic arithmetic average is:

```text
Average Rating = Sum of Eligible Ratings / Number of Eligible Reviews
```

For example:

| Review | Rating |
|---|---:|
| Review 1 | 5 |
| Review 2 | 4 |
| Review 3 | 4 |
| Review 4 | 3 |
| Review 5 | 5 |

```text
Average Rating = (5 + 4 + 4 + 3 + 5) / 5
               = 4.2
```

The displayed rating may be rounded according to a consistent presentation rule.

### 9.1 Rating Distribution

Pellora may also display the distribution of ratings.

| Rating | Number of reviews |
|---|---:|
| 5 stars | 2 |
| 4 stars | 2 |
| 3 stars | 1 |
| 2 stars | 0 |
| 1 star | 0 |

This helps customers understand the overall rating distribution rather than relying only on an average.

### 9.2 Eligible Reviews

Only reviews that satisfy the finalized visibility and eligibility rules should contribute to public rating aggregates.

Hidden, rejected, or removed reviews should not automatically count toward public ratings.

The exact aggregate policy should be documented before implementation.

## 10. Provider Responses

Pellora may allow providers to respond to customer reviews.

A provider response can:

- Acknowledge positive feedback.
- Address customer concerns.
- Clarify service-related misunderstandings.
- Explain how an issue was handled.

A response should not contain:

- Customer personal information.
- Private booking details.
- Threatening or abusive language.
- Confidential business information.

### 10.1 Response Structure

A provider response may contain:

| Field | Description |
|---|---|
| Response ID | Unique identifier |
| Review ID | Associated review |
| Provider ID | Responding provider |
| Message | Response content |
| Created at | Submission timestamp |
| Updated at | Last modification timestamp |

The provider should be allowed to respond only to reviews associated with their business.

Whether providers can edit or delete responses remains a product decision.

## 11. Review Editing and Deletion

Customers may need to correct mistakes or update feedback.

Potential capabilities include:

- Edit review rating.
- Edit review comment.
- Delete review.
- Request removal.

The final editing window and deletion policy have not been finalized.

If editing is supported:

- Preserve the review's original identity.
- Update the modification timestamp.
- Validate the review owner.
- Maintain an audit record where appropriate.
- Recalculate rating aggregates.

Deleting a review should not silently erase relevant moderation or audit history.

## 12. Review Moderation

Moderation helps maintain a trustworthy review environment.

Potential moderation reasons include:

- Harassment.
- Hate speech.
- Personal information exposure.
- Spam.
- Fake reviews.
- Threats.
- Irrelevant content.
- Advertising.
- Abusive language.

### 12.1 Moderation Workflow

```mermaid id="3v5n8k"
flowchart TD
    A[Review Submitted] --> B[Validation]
    B --> C[Automated or Manual Moderation]
    C --> D{Acceptable?}
    D -->|Yes| E[Publish Review]
    D -->|Needs Review| F[Pending Moderation]
    D -->|No| G[Hide or Reject Review]
    F --> H[Administrator Review]
    H --> I{Decision}
    I -->|Approve| E
    I -->|Reject| G
```

Moderation should be applied consistently.

Negative feedback alone should not be a reason to remove a review.

### 12.2 Customer Reporting

Customers and providers may be allowed to report reviews they believe violate platform rules.

A report may include:

- Reported review ID.
- Reporting user.
- Reason.
- Optional explanation.
- Submission timestamp.
- Report status.

Reports should be reviewed according to an administrative process.

## 13. Review Integrity and Fraud Prevention

Pellora should discourage fake reviews and rating manipulation.

Potential protections include:

- Completed-booking eligibility.
- One review per booking.
- Authenticated review submission.
- Ownership verification.
- Rate limiting.
- Duplicate submission prevention.
- Suspicious activity monitoring.
- Controlled review editing.
- Administrative moderation.

The platform should avoid claiming that a review is verified unless its eligibility has actually been validated.

A verified-booking indicator may be introduced to communicate that a review is associated with a completed Pellora booking.

## 14. Provider Reputation

Provider ratings may influence customer discovery and booking decisions.

Potential provider profile information includes:

- Average rating.
- Total published reviews.
- Rating distribution.
- Recent reviews.
- Service-specific feedback.

Ratings should not be the only factor in provider ranking.

Other factors may include:

- Service relevance.
- Availability.
- Location.
- Service price.
- Provider eligibility.
- Customer preferences.

Any ranking algorithm should be transparent enough to support consistent and fair discovery behavior.

## 15. Service-Level Ratings

Pellora may eventually support ratings for individual services.

For example, customers could evaluate:

- Haircut service.
- Facial service.
- Bridal makeup.
- Massage service.

Service-level ratings should be based on reviews associated with the relevant service.

Provider-level and service-level aggregates should remain distinct.

The initial review model may use a single rating associated with the completed booking and provider.

Additional rating dimensions should be introduced only when there is a clear product requirement.

## 16. Notifications

Review-related notifications may include:

| Event | Recipient | Purpose |
|---|---|---|
| Booking completed | Customer | Invite customer to review |
| Review published | Customer | Confirm review visibility |
| Provider response submitted | Customer | Inform customer of response |
| Review reported | Administrator | Trigger moderation workflow |
| Moderation decision | Customer | Communicate applicable decision |

Notification delivery should follow the central notification domain.

A review should not fail to save because a notification provider is unavailable.

## 17. Review Data Privacy

Review information may be publicly visible, but customer identity must be protected appropriately.

Pellora should:

- Use controlled customer display names.
- Avoid exposing account email addresses.
- Avoid exposing phone numbers.
- Avoid exposing home addresses.
- Prevent unauthorized review access.
- Restrict moderation information to authorized roles.
- Avoid placing sensitive data in review metadata.

Customers should be informed about which review information is publicly displayed.

## 18. Administrative Management

Administrators may need to:

- View reported reviews.
- Review moderation queues.
- Hide or reject policy-violating content.
- Restore incorrectly hidden reviews.
- Investigate suspicious review activity.
- Review provider responses.
- Inspect moderation history.

Administrative actions should be permission-controlled and auditable.

Ordinary administrators should not be able to silently alter customer ratings.

## 19. Reporting and Analytics

Useful review metrics include:

- Total reviews.
- Average rating.
- Rating distribution.
- Reviews per provider.
- Reviews per service.
- Review submission rate.
- Moderation queue size.
- Reported review count.
- Provider response rate.

Analytics should use appropriate aggregation and access controls.

Internal reporting should distinguish between submitted, published, hidden, and rejected reviews.

## 20. Testing Scenarios

### Review Eligibility

- Customer reviews their completed booking.
- Customer cannot review another customer's booking.
- Customer cannot review a requested booking.
- Customer cannot review a cancelled booking.
- Customer cannot review a no-show booking.
- Duplicate reviews for the same booking are rejected.

### Rating Validation

- Valid rating is accepted.
- Rating below minimum is rejected.
- Rating above maximum is rejected.
- Invalid rating type is rejected.
- Rating aggregate is calculated correctly.

### Review Management

- Customer can access their own review.
- Customer cannot edit another customer's review.
- Provider can respond only to associated reviews.
- Review visibility follows moderation status.
- Editing updates aggregates.
- Removal does not erase required audit history.

### Moderation

- Reported review enters the moderation workflow.
- Authorized administrator can review reports.
- Moderation decisions are recorded.
- Negative but policy-compliant reviews remain eligible for publication.
- Hidden reviews are excluded from public aggregates according to policy.

### Security and Privacy

- Public responses do not expose private customer data.
- Unauthorized users cannot access moderation records.
- Review submission is rate-limited.
- Provider ownership is validated.

## 21. Related Documentation

- [Domain Overview](domain-overview.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Notifications Domain](notifications-domain.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Business Rules](business-rules.md)
- [Notification System](../backend/notifications-system.md)
- [API Security](../security/api-security.md)
- [Testing Strategy](../testing/testing-strategy.md)

---

**Document status:** Initial reviews and ratings domain definition.

**Important:** Review editing rules, moderation statuses, rating aggregation policies, provider responses, service-level ratings, and public identity display rules remain subject to product decisions.