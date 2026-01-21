# Running macOS Calendar Events on a Specific Machine Only

## Background

The macOS **Calendar** application is designed around iCloud synchronization.
Events created under the same Apple ID are automatically synced to all Macs
logged in with that account.

As a result, calendar events such as:

- “Open an application at a scheduled time”
- “Run an Automator / script via a calendar alert”

will unintentionally fire on **multiple Macs at the same time**.

This behavior is by design.
There is no option in Calendar to specify
“run this event on a specific Mac only.”

## Problems

- Execution environments differ between Macs  
  (macOS version, CPU architecture, PATH, Python, shell, etc.)
- Events firing on unintended machines can cause accidents
- Adding hostname checks or conditional logic inside Automator
  significantly reduces maintainability

## Adopted Conclusion (Operational Rule)

**Use machine-specific application or script names.**

## Concrete Method

### Example: Separate by application bundle name

/Applications/KLayoutNightlyBuild_Sequoia.app  
/Applications/KLayoutNightlyBuild_Tahoe.app

In the Calendar event, specify an application name
that exists **only on the intended Mac**.

On other Macs, the file does not exist, so nothing happens.
The event is silently skipped without errors.

## Advantages of This Approach

- Works with (not against) iCloud calendar synchronization
- No conditional logic or hostname checks required
- Robust against environment differences
- Safe by design: non-existent files are never executed

## Alternatives Considered and Rejected

- Hostname-based branching (hard to maintain)
- Separate calendars (sync management becomes fragile)
- Switching to launchd (loses calendar-based scheduling)

## Conclusion

Designing calendar-triggered tasks so that they
**can only run on machines where the target file exists**
is the simplest and most robust solution.

This approach remains effective even as Automator becomes deprecated
and macOS execution environments continue to diverge.
