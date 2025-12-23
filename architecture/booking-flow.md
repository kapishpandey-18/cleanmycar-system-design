# Booking Flow

CleanMyCar supports three primary cleaning offerings—Express, Scheduled, and Subscription—plus detailing/workshop services that follow the same lifecycle: request → assignment → execution → completion.

## Common Lifecycle
1. **Request:** User selects service type, vehicle, location, and desired timing. The client calls the Booking API with contextual metadata (plan, wallet credits, add-ons).
2. **Validation:** Booking module validates availability, pricing rules, and promotion eligibility. Conflicts (overlapping slots, partner downtime) are rejected early.
3. **Assignment:**
   - Express: Prefers on-duty in-house cleaners within proximity, using latest telemetry.
   - Scheduled: Looks at calendar availability, travel buffers, and SLA commitments.
   - Subscription: Uses recurring slots per customer to auto-assign the same crew unless overrides exist.
   - Detailing/Workshop: Runs partner ranking based on specialization, distance, and rating.
4. **Execution:** Partner app receives job notification, marks status (`pending → in_progress → completed`). Photos, notes, and upsells are captured during this stage.
5. **Completion:** Payment is captured or settled against wallet, customer receives invoice, and partner earnings flow into the payout pipeline. Admin dashboard reflects status for audit.

## Express Clean
- Designed for urgent washes within 30 minutes.
- Assignment engine targets on-campus cleaners with shortest travel time.
- Pricing includes urgent surcharge; completion requires before/after photos.

## Scheduled Clean
- Customer selects future date/time. System enforces capacity per complex and ensures partner rest windows.
- Reschedules and cancellations feed into penalty tracking and customer notifications.

## Subscription (Recurring)
- Customers choose plans (e.g., 12 washes/month). Booking service pre-generates upcoming slots.
- Partners see subscription queues and acknowledge readiness per slot.
- If a partner becomes unavailable, the system reassigns while notifying the customer.

Throughout each flow, the admin dashboard maintains oversight for escalations, manual reassignments, and SLA monitoring.
