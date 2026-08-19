# Project Updates

## API Changes

### Fixed Session Status WebSocket Bug
**File:** `api/app/services/sessions/end_handler.rb`

**Issue:** 
When an unexpected error occurred during an interview (marking the session `end_reason` as `error`), but a candidate or assessor manually ended the session gracefully shortly after, the backend updated the database to overwrite the `error` state. However, it skipped publishing the new `session_status` over WebSockets to the client due to an early `return`. Because of this, the frontend UI remained stuck showing the error screen instead of updating to the finished status.

**Fix:**
Injected the missing `publish_status_update` call right before the early return, ensuring the UI stays in sync.

```diff
      if @session.ended?
        manual = %w[manual_candidate manual_assessor]
        if manual.include?(reason.to_s) && @session.end_reason == 'error'
          @session.update_column(:end_reason, reason.to_s)
+         publish_status_update
        end
        return @session
      end
```
