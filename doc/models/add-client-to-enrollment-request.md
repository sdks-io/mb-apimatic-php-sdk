
# Add Client to Enrollment Request

Add Client To Enrollment Request Model

## Structure

`AddClientToEnrollmentRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `string` | Required | The client IDs of the clients to add to the specified enrollments. | getClientId(): string | setClientId(string clientId): void |
| `classScheduleId` | `int` | Required | The class schedule IDs of the enrollments to add the clients to. The ClassScheduleId can be found in GetEnrollments as the EnrollmentId. | getClassScheduleId(): int | setClassScheduleId(int classScheduleId): void |
| `enrollDateForward` | `?DateTime` | Optional | Enroll the clients from this date forward. `EnrollDateForward` takes priority over open enrollment.<br>Default: **null** | getEnrollDateForward(): ?\DateTime | setEnrollDateForward(?\DateTime enrollDateForward): void |
| `enrollOpen` | `?(DateTime[])` | Optional | Enroll for selected dates. | getEnrollOpen(): ?array | setEnrollOpen(?array enrollOpen): void |
| `test` | `?bool` | Optional | When `true`, input information is validated, but not committed.<br /><br>Default: **false** | getTest(): ?bool | setTest(?bool test): void |
| `sendEmail` | `?bool` | Optional | When `true`, indicates that the client should be sent an email. An email is only sent if the client has an email address and automatic emails have been set up. <br /><br>Default: **false** | getSendEmail(): ?bool | setSendEmail(?bool sendEmail): void |
| `waitlist` | `?bool` | Optional | When `true`, the client is added to a specific enrollments waiting list.<br>Default: **false** | getWaitlist(): ?bool | setWaitlist(?bool waitlist): void |
| `waitlistEntryId` | `?int` | Optional | The waiting list entry to add. Used to add a client to an enrollment from a waiting list entry. | getWaitlistEntryId(): ?int | setWaitlistEntryId(?int waitlistEntryId): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId4",
  "ClassScheduleId": 238,
  "EnrollDateForward": "2016-03-13T12:52:32.123Z",
  "EnrollOpen": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "Test": false,
  "SendEmail": false,
  "Waitlist": false
}
```

