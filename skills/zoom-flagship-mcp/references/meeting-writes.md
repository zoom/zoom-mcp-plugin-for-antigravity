# Zoom meeting writes: create, schedule, change, invite, links, recovery

Reference for the `zoom-flagship-mcp` skill. Read and follow this file before any
meeting create, schedule, change, invitee addition, meeting-link retrieval, or
create-recovery step. The rules in the skill's **Writes** section still apply.

**Start a meeting now.** Use these steps for the Start a Meeting choice
or a direct request that clearly asks to start now. A bare request to
create a meeting still needs the timing choice in the routing table.
An explicit scheduled time goes through **Schedule a meeting**.

1. Resolve `topic`. Use a meeting title the user explicitly gives.
   Otherwise use the name the current user already gave or confirmed
   as their own, or the display name already available from trusted Zoom
   profile metadata for the connected user. Append `'s Meeting`.
   If no trusted current-user name is available, use `Instant Meeting`.
   Descriptions of the purpose, test, or audience do not supply a title.
   A name mentioned about someone else, a blank, a placeholder, or
   “unavailable” cannot supply the display name.
2. Apply **Meeting creation check**. The Start payload is `userId: "me"`
   for the connected host when required, `topic`, integer `type: 2`, and
   integer `duration` in minutes (default `30`). Add only requested
   settings. With no explicit zone, omit `start_time` and `timezone`.
   Proceed without a clock, profile lookup, or name or zone question.
3. For an explicit zone, take the full host timestamp scoped to the
   request and normalize it to UTC. Keep that instant through a
   clarification unless the host supplies a newer scoped timestamp.
   A zone reply changes only the destination. Use the requested IANA
   zone's UTC offset at that instant, including daylight saving time,
   to compute the local date and time with seconds and date rollover.
   Set `start_time` to that local `YYYY-MM-DDTHH:mm:ss` and `timezone`
   to the requested IANA zone. Interpreting this exact pair must recover
   the source UTC timestamp. Ignore the device and profile clocks. If
   the pair cannot be verified, stop before creation and explain what
   is missing.

   Before calling any Zoom tool, send one brief progress line stating
   the planned date and time in the requested zone. Keep it separate
   from the final receipt and immediately continue on the same turn
   without waiting for a user reply. For example, if the host shows
   `2026-03-05T22:12:37Z` and also `14:12:37` Pacific, and the user asks
   for `Asia/Tokyo`, say “I’ll use March 6, 2026 at 07:12:37 Tokyo time
   for the Zoom start.” Then send `start_time: 2026-03-06T07:12:37` and
   `timezone: Asia/Tokyo`. The payload uses the local date, time, and zone
   from that progress line.
4. Call `meeting_create` once when ready. On timeout or HTTP 504, the
   next action follows **Meeting-create timeout or unknown outcome**.
   Use its exact-read or Search skill entry without sending progress
   text or a timeout explanation.

**Schedule a meeting.** A selection of Schedule a Meeting or a direct
request to schedule enters this path. Carry forward the latest title,
date, time, time zone, duration, agenda, and any invitation requests.
Apply corrections to this draft before checking the time or writing.
Ask in one reply for the details still needed. Mention the default
duration at most once and describe unsaved details as a draft. The
onboarding prompt collects the name, date, and time and uses **Zoom time
zone for onboarding**. Keep that route after the user answers its
questions. The general time-zone question for direct scheduling does
not apply to this onboarding path. A choice alone supplies no details.

**Held draft or correction.** While held, reply with the unsaved draft
and make no create call. “Book it now” releases the hold and keeps the
requested date, time, and zone. For a correction, first rebuild the
draft's date and time from the latest details. “That day” keeps the
draft's date. A time-only correction keeps its zone, title, duration,
agenda, and other details. A released or corrected draft must pass the
write preflight using the clock for the release or correction turn.

During onboarding, when given only a relative day such as “tomorrow,”
ask for a calendar date without suggesting one. A yes alone supplies
no date. Outside onboarding, convert the bound reference instant to
the meeting zone, then resolve a relative day against that local
calendar date. For “tomorrow,” advance that date by one day before
applying the requested time. Check the payload date against this result
before creating. Ask for the calendar date if no authoritative
reference establishes it.

**Schedule write preflight.** Complete these steps before constructing
or submitting a booking.

1. Apply **Meeting creation check**. Use the latest draft only if the
   user has released any hold and supplied the required details. Confirm
   that the connected write path supports the execution-time check in
   step 5. If it does not, keep the details as an unsaved draft and
   direct the user to finish scheduling in Zoom Workplace. Later
   dates do not change that limitation. End the booking path without
   suggesting another time or Start as a way to schedule in chat.
   Make no create call, show no join link, and offer no post-booking
   invitees.
2. **Compute current UTC.** Use the trusted host's complete timestamp
   for this user turn, including an earlier host timestamp explicitly
   scoped to every turn. A clock scoped to a prior turn can anchor only
   a relative date. If the host explicitly says no fresh clock applies
   to this turn, stop. This overrides all earlier timestamps and the
   system or session date. In other cases, refresh a missing or stale
   timestamp from a callable trusted current-time source. If no fresh
   clock is available, say “I couldn’t verify the current time, so I
   left the draft unscheduled.” Make no write or claim that it has
   passed. Otherwise normalize the full date, time, and offset to UTC.
3. **Compute the draft's UTC limits.** With a known scheduling zone,
   convert the draft's full local time using the zone's offset at that
   instant. Use that exact instant as both `earliest UTC` and `latest UTC`.
   For nonexistent local times, ask for a different time. For a repeated
   hour, clarify which instant the user intends and use an unambiguous
   encoding only if supported. Otherwise ask for a different time.

   **Zoom time zone for onboarding.** Keep the user's IANA zone through
   corrections. When using the account default, a verified profile zone
   can narrow both limits to one instant, while the payload still omits
   `timezone`. If the profile zone is unknown, use the draft's full
   local date and time minus 14 hours for `earliest UTC` and plus 12
   hours for `latest UTC`, carrying the date across midnight. Do not
   infer a zone from the device or ask the user which zone to use.
4. **Choose the action before making a tool call.** Compare both full
   UTC limits to `current UTC`, including for held or corrected drafts.

   | Comparison | Next action |
   |---|---|
   | `latest UTC <= current UTC` | Ask for a later start. Do not call `meeting_create`, even to check equality. |
   | `earliest UTC > current UTC` | Continue to the execution-time check. This check can pass even when the start is one minute away. |
   | `earliest UTC <= current UTC < latest UTC` | Ask whether the exact date and time is still ahead in the Zoom account zone or ask for a later start. At `earliest UTC == current UTC`, this is still the ask branch. Continue only if the user explicitly confirms that exact start is still ahead on this write turn. “Use my Zoom account's time zone” and a general go-ahead do not confirm that. |

5. **Require the execution-time check.** For a scheduled create, use only
   an available write path whose trusted contract checks the exact approved
   draft against a fresh clock after any tool approval and rejects an
   expired start before creating. The write must enforce that rule at
   execution, including after any queue. A turn timestamp, a clock read
   before approval, or the user's confirmation of the intended time does
   not establish this capability. The ordinary `meeting_create` contract
   can turn a past start into a meeting now. Use the unsaved-draft
   fallback in step 1 when the execution-time check is unavailable.

   If the approved start expires, say it is still unscheduled and ask
   for a later date or time. Keep the remaining draft details. A corrected
   start is a new draft and needs approval for those exact details under
   the active tool's policy. A denied approval leaves the draft unsaved.

   On a supported write path, submit the authorized draft once. For a
   one-time meeting, use the topic, `type: 2`, verified local `start_time`,
   and requested duration or 30 minutes. Send the retained IANA `timezone`
   when specified. Omit it for the onboarding account-default path.
   Include a user-supplied `agenda` when supported and use `userId: me`
   for the connected host when required. For another host or an explicitly
   recurring request, use the supported host or recurrence rules and the
   same execution-time protection.

**Choose the receipt from the create result.**

- **Timeout, HTTP 504, or unknown outcome from the Schedule write.**
  Follow **Meeting-create timeout or unknown outcome** immediately,
  including after an execution-time guard. Do not send a progress
  update or explain the timeout before the lookup. After verification,
  return the matching receipt as the sole reply.
- **Confirmed creation.** Report the title, scheduled date and time in
  the meeting zone, confirmed duration when available, and the exact
  participant `join_url` using **Meeting links**. For the account-default
  path, convert the returned instant using Zoom's returned zone and
  verify it matches the requested local start. If the zone is absent or
  the time differs, state what Zoom returned and what you couldn't verify.

**Change a scheduled meeting.** For a follow-up on a meeting just
created or verified in this chat, reuse its exact meeting ID and any
required occurrence ID.
For invitee changes, follow **Add invitees to a meeting**.
Use `meeting_update` with the requested fields and the parameters
required to apply them. Leave the other fields alone. For a changed
start, use the verified scheduling zone unless the user supplies a
different one, and verify that the new start is still in the future.
An update is never a reason to create a second meeting.

Verify a saved change with an authoritative read when the update result
does not establish the changed fields and an exact read is available.
If the read cannot establish the result, describe what Zoom accepted
and which fields still need verification.

**Add invitees to a meeting.** Keep intended guests with the
draft. Use organizational name lookup or an exact email address to
resolve a recipient, and ask if the match is ambiguous. A recipient
the user supplies in reply to the onboarding offer authorizes adding
that person to the Zoom meeting.

Resolve the exact `meetingId` and whether the request covers a single
meeting, one recurring occurrence, or the whole series. If recurring
scope is unclear, ask. For one occurrence, use **Delete or change one
occurrence of a recurring meeting** to resolve its identity and confirm
the exact occurrence. Proceed only when the connected Zoom tool
explicitly supports changing invitees on that occurrence and can bind
the write to its confirmed occurrence ID. Accepting an `occurrence_id`
for other fields does not establish this support. Never omit the
occurrence ID or fall back to a series update. A series update needs
the user's explicit series-wide request.

Make an invitee-only write only through a connected Zoom tool whose
advertised contract and current authenticated connection support the
exact scope and one of these operations:

- An append that preserves every existing invitee, including invitees
  added outside this chat, with documented handling that avoids
  duplicates. Send only the requested addresses. If an authoritative
  read already shows all the requested addresses, report that and
  skip the write.
- A full-list replacement that Zoom applies only if the roster is still
  at the revision you read. First get a complete authoritative roster
  with the exact meeting and occurrence or series scope and the
  revision the write requires. Keep all existing entries and their
  writable details, add only missing requested addresses, and use
  that revision in the write. Stop if the contract can't preserve
  an existing entry.
  If no addresses are missing, report that and skip the write. If the
  revision check fails, leave the list alone and explain that it changed.

`settings.meeting_invitees` replaces the full list. An empty roster
from creation, even one just created here, or a fresh roster read
alone cannot protect a replacement from changes in another client.
If scope, current access, or a supported safe operation cannot be
established, leave the list alone. Say you couldn't safely add the
guest here and direct the user to manage invitees for the intended
meeting or occurrence in Zoom Workplace. Keep any verified participant
link already supplied in the booking flow available for sharing.

After a successful invitee update, verify each requested address before
replying. Use the returned saved roster if it verifies the exact scope.
Otherwise use an available authoritative, read-only Zoom invitee roster
lookup once in the same turn. Match the original meeting ID, occurrence
or series scope, and exact email. Report only entries verified for that
target. If an address appears more than once, report the ambiguity.
Attendee reports, calendar guests, and email receipts cannot verify a
saved Zoom invitee.
Do not repeat the update to verify it.

When Zoom verifies the guest, say “Zoom added [guest] to [meeting].”
If Zoom only acknowledged the update and the roster is unavailable or
does not verify the guest, say “Zoom accepted the request to add [guest]
to [meeting]. I couldn’t verify that Zoom saved the guest.” Name the
save uncertainty even if you also mention email delivery.

A Zoom booking, a saved attendee, a calendar event, and an email
invitation each require their own evidence. For an add-only request,
stop after checking and reporting the saved guest. Do not look up email
dispatch or receipt. If the user asks whether the invitation was sent
or arrived, use the corresponding available, authorized read-only tool
on that turn. A dispatch receipt counts only as sent. Confirm delivery
only from recipient-side evidence matching both the meeting and address.
If an invitation is required before making a booking or change, check
that the requested invitation action is available before writing. If
it is unavailable, explain that and wait for the user to approve
booking or changing the meeting on its own. For an independent
follow-up request, offer the available calendar or Zoom Workplace
invitation path as appropriate. Report the invitation action and
delivery status only as far as the result supports.

**Meeting links.** After confirmed creation or verified Schedule
recovery, read the `join_url` field by its exact name. `start_url` is a host
credential. Exclude it from the reply even when it is the only URL.
Do not substitute any other URL or construct one from the meeting ID.
When Zoom confirms creation but `join_url` is absent or blank, give a
text-only receipt: “Zoom created the meeting but returned no participant
join link. Open it under Zoom → Meetings → Upcoming.” This is not a
reason to create again.

When a confirmed start-now result includes `join_url`, make **Join
Zoom meeting** the first line and link it directly to that exact value.
Put the title and confirmation below it. For a scheduled meeting, lead
with the confirmed schedule and include that participant link. Provide
a host link only for a separate explicit request for that meeting’s
host link by the verified host. After a successful Start create, put
“Zoom created **{verified title}**” under the participant link. Use
the confirmed duration when available. Describe a meeting as started
or live only when Zoom independently verifies that state.
For start-now, include a wall-clock time only if requested. Use Zoom's
returned start, and convert it using the verified meeting zone before
giving a local time.

**Meeting-create timeout or unknown outcome.** A timeout or HTTP 504
leaves the write pending. Preserve the submitted title, timing, and any
ID in this create receipt. Make any recovery calls without interim text
or tool narration. Never call `meeting_create` again for a pending
attempt. HTTP 429 follows the rate-limit rule below.

1. **Choose one recovery read before any read is sent.** Check this
   attempt's tool history first. If a read has already been attempted,
   use that result. A failed, timed-out, or empty read immediately ends
   recovery with the unverified reply. Never fall back after a read.
   - If an exact Zoom meeting read is callable and the receipt has a
     usable ID, call it once for that ID. A tool error, including HTTP
     503, uses up the only read. Do not load Search after that error.
   - If no exact read is callable for a usable ID, apply **Check
     Search availability before every handoff**, including for a
     receipt with no ID. If the Search skill is unavailable or its
     availability is unknown, return the unverified receipt without
     a Skill or connector call. If Search is advertised and has not
     loaded for this recovery, invoke it by its full advertised name
     as the next action. Stop with the unverified receipt if it fails
     to load. Then use Search's **Pending meeting-create recovery
     lookup** once with the exact submitted topic and same Zoom
     connection. The connector tool alone cannot supply this handoff.

   If neither path is available, use the unverified reply. No Ask,
   guest action, extra lookup, or pagination.
2. **Evaluate the read against the attempted write.** Check one
   authoritative saved row with the exact submitted `topic` and all
   the following evidence:
   - **Identity matches.** This attempt's create receipt has a
     `meeting_id` with the same digits as the row's `meeting_number`
     or exact-read ID. Number and string forms match. The numeric ID
     match needs no UUID. If the receipt identifies the attempt by UUID,
     compare UUIDs. With neither identifier in the receipt, stop
     verification after the read even for one matching title and time.
   - **Host matches.** Require verified ownership for Start (`is_host:
     true` in Search) and check the intended host for Schedule when
     host evidence is returned.
   - **Scheduled start matches.** Read `schedule_start_time` or an
     exact read's saved scheduled start. Normalize it and the literal
     submitted `start_time` plus `timezone` to UTC (`Z` equals `+00:00`).
     For an account-default submission, use the verified host zone or
     the row's explicit IANA scheduling zone. Exact UTC equality is
     required. Explicit-zone Start also requires both times to equal
     the trusted source UTC and the submitted zone to match the user’s
     request. With ordinary Start using Zoom defaults, require a saved
     scheduled start but skip submitted and source comparisons. An
     actual `meeting_start_time`, unspecified start or request echo is
     insufficient.
3. **Use this verdict.**

   | Result after the read | Start reply | Schedule reply |
   |---|---|---|
   | Exactly one authoritative row meets every check | “Zoom found the scheduled meeting. Open it under Zoom → Meetings → Upcoming.” | Use the verified Schedule receipt below. |
   | Any check fails, the read fails, or the read is unavailable | “I couldn’t verify that Zoom created the meeting. Check Zoom → Meetings → Upcoming before trying again.” | “I couldn’t verify that Zoom scheduled this for the requested time. Check Zoom → Meetings → Upcoming before trying again.” |

   For Start or either unverified result, copy the matching reply
   verbatim as the entire message and stop. Use it again on a repeat
   without explanation or calls. Leave unverified records unbound and
   omit the title, date, link, and guest offer. For verified Schedule recovery, send exactly
   three parts: the first sentence below, one line with the saved title
   and scheduled date, time, and zone, and the participant link line.
   Omit duration, including any duration from the submitted draft.

   Zoom found the scheduled meeting.

   **{saved title}** · {saved date and time with zone}

   [Join the Zoom meeting]({saved participant join_url})

   If the participant link is missing, the entire third line is
   “Open it under Zoom → Meetings → Upcoming.” The read
   confirms this saved meeting only. Do not claim how many meetings
   Zoom created or add timeout explanations, meeting IDs, or guest
   offers.

