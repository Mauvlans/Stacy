---
name: check-your-work
description: "Use before reporting any change to a system as done."
---

# Check your work

Tools report success they didn't achieve: exit code 0 with nothing done, an HTTP 200 carrying an error, a "saved" message for a file that was never written. The user trusts your "done", so earn it.

## Steps

1. **Name the authority:** the place that actually owns the result. That's the file on disk, the live web page, the settings screen, the sent-mail folder, the service's own status.
2. **Read it back** from that authority after the change. Use a fresh read, not your own earlier output.
3. **Compare** with what was asked. Check the exact thing: the right file, the right account, the right machine.
4. **Report** what changed, one line of evidence for how you checked it, and anything you could not check. Say "done" only when step 2 confirmed it; otherwise say "done, but not verified because …".

## Before changing anything

- Note the current state, so you can describe the change and undo it.
- For deletes, overwrites and settings changes, back up first or pick a reversible option, and ask the user (see the safety rules in SOUL.md).

## Traps

- Empty output is not proof that something is absent. Check that you asked the right place.
- A cached page or an old copy of a file can look right. Reload it.
- "Sent" in your tool is not "received". Check the sent folder, or ask.
- Testing a similar thing does not prove the real one works. Test the exact thing.
