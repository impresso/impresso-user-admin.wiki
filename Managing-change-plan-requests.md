This page explains the process of handling **plan change** requests in `impresso-user-admin`.

## Overview of the Process

### Requesting a Plan Change
Users request to change their subscription plan through the user interface, sending the celery task `impresso.tasks.email_plan_change`. This generates a `UserChangePlanRequest` object in the system, which contains the requested plan and the request status (Pending by default) and two email messages: one to the user email address, as receipt, and one to the Admin users mailbox.
Admin users **accept** or **reject** all pending requests in the `/admin/impresso/userchangeplanrequest/` view simply by changing their statuses. Please note that rejection maintains the user’s current plan. Admin can write *note* explaining the reason for rejection.

### System Actions on Approval

The user's subscription plan is updated to the requested plan.
    A confirmation email is automatically sent to the user:
        The email includes the approved plan and next steps.
    The user's UserBitmap is updated to reflect the new plan.
    The user will need to accept the platform’s terms to fully activate the plan.

4. Rejecting a Request

    Open the pending request.
    Change the Status to Rejected.
    Provide a clear reason in the Notes field (e.g., "Request denied due to invalid eligibility").
    Save the changes.

System Actions on Rejection

    The user’s subscription plan remains unchanged.
    A rejection email is automatically sent to the user:
        The email includes the rejection reason and any additional notes.
    The user’s UserBitmap remains as is.

5. Following Up

After approving or rejecting a request:

    Confirm that emails are sent successfully by checking the system logs or email outbox (if enabled in the admin interface).
    If there are issues, contact the technical support team for assistance.

Important Notes

    Plan Change Approvals: Ensure the requested plan aligns with the user's eligibility criteria before approval.
    Clear Communication: Use the Notes field to provide concise, helpful information for both approvals and rejections.
    Term Acceptance: Users must accept updated terms for their new plan to be fully activated.

FAQs
Q: Can I undo an approval or rejection?

Yes, you can edit the status of a request and save the changes. However, this action will not trigger a new email. If necessary, notify the user manually.
Q: What if the user disputes a rejection?

Review the request details and user feedback. If the rejection was an error, update the status to Approved and re-send the approval email.
Q: How do I check the status of a user’s subscription?

    Navigate to the Users section in Django Admin.
    Locate the user’s profile to view their current plan and UserBitmap status.