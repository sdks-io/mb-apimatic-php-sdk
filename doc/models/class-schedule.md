
# Class Schedule

Represents a single class instance. The class meets at the start time, goes until the end time.

## Structure

`ClassSchedule`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `classes` | [`?(MClass[])`](../../doc/models/m-class.md) | Optional | Contains information about a class. | getClasses(): ?array | setClasses(?array classes): void |
| `clients` | [`?(Client[])`](../../doc/models/client.md) | Optional | Contains information about clients. | getClients(): ?array | setClients(?array clients): void |
| `course` | [`?Course`](../../doc/models/course.md) | Optional | A course. | getCourse(): ?Course | setCourse(?Course course): void |
| `semesterId` | `?int` | Optional | The semester ID for the enrollment (if any). | getSemesterId(): ?int | setSemesterId(?int semesterId): void |
| `isAvailable` | `?bool` | Optional | When `true`, indicates that the enrollment shows in consumer mode, has not started yet, and there is room in each class of the enrollment.<br /><br>When `false`, indicates that either the enrollment does not show in consumer mode, has already started, or there is no room in some classes of the enrollment. | getIsAvailable(): ?bool | setIsAvailable(?bool isAvailable): void |
| `id` | `?int` | Optional | The unique ID of the class schedule. | getId(): ?int | setId(?int id): void |
| `classDescription` | [`?ClassDescription`](../../doc/models/class-description.md) | Optional | Represents a class definition. The class meets at the start time, goes until the end time. | getClassDescription(): ?ClassDescription | setClassDescription(?ClassDescription classDescription): void |
| `daySunday` | `?bool` | Optional | When `true`, indicates that this schedule occurs on Sundays. | getDaySunday(): ?bool | setDaySunday(?bool daySunday): void |
| `dayMonday` | `?bool` | Optional | When `true`, indicates that this schedule occurs on Mondays. | getDayMonday(): ?bool | setDayMonday(?bool dayMonday): void |
| `dayTuesday` | `?bool` | Optional | When `true`, indicates that this schedule occurs on Tuesdays. | getDayTuesday(): ?bool | setDayTuesday(?bool dayTuesday): void |
| `dayWednesday` | `?bool` | Optional | When `true`, indicates that this schedule occurs on Wednesdays. | getDayWednesday(): ?bool | setDayWednesday(?bool dayWednesday): void |
| `dayThursday` | `?bool` | Optional | When `true`, indicates that this schedule occurs on Thursdays. | getDayThursday(): ?bool | setDayThursday(?bool dayThursday): void |
| `dayFriday` | `?bool` | Optional | When `true`, indicates that this schedule occurs on Fridays. | getDayFriday(): ?bool | setDayFriday(?bool dayFriday): void |
| `daySaturday` | `?bool` | Optional | When `true`, indicates that this schedule occurs on Saturdays. | getDaySaturday(): ?bool | setDaySaturday(?bool daySaturday): void |
| `allowOpenEnrollment` | `?bool` | Optional | When `true`, indicates that the enrollment allows booking after the enrollment has started. | getAllowOpenEnrollment(): ?bool | setAllowOpenEnrollment(?bool allowOpenEnrollment): void |
| `allowDateForwardEnrollment` | `?bool` | Optional | When `true`, indicates that this the enrollment shows in consumer mode, the enrollment has not started yet, and there is room in each class of the enrollment. | getAllowDateForwardEnrollment(): ?bool | setAllowDateForwardEnrollment(?bool allowDateForwardEnrollment): void |
| `startTime` | `?DateTime` | Optional | The time this class schedule starts. | getStartTime(): ?\DateTime | setStartTime(?\DateTime startTime): void |
| `endTime` | `?DateTime` | Optional | The time this class schedule ends. | getEndTime(): ?\DateTime | setEndTime(?\DateTime endTime): void |
| `startDate` | `?DateTime` | Optional | The date this class schedule starts. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The date this class schedule ends. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `staff` | [`?Staff`](../../doc/models/staff.md) | Optional | The Staff | getStaff(): ?Staff | setStaff(?Staff staff): void |
| `location` | [`?Location`](../../doc/models/location.md) | Optional | - | getLocation(): ?Location | setLocation(?Location location): void |
| `frequencyType` | [`?string(FrequencyTypeEnum)`](../../doc/models/frequency-type-enum.md) | Optional | The class schedule recurrence type. | getFrequencyType(): ?string | setFrequencyType(?string frequencyType): void |
| `frequencyInterval` | `?int` | Optional | The interval between class schedule occurencies. | getFrequencyInterval(): ?int | setFrequencyInterval(?int frequencyInterval): void |

## Example (as JSON)

```json
{
  "Classes": [
    {
      "ClassScheduleId": 50,
      "Visits": [
        {
          "AppointmentId": 196,
          "AppointmentGenderPreference": "Male",
          "AppointmentStatus": "Booked",
          "ClassId": 140,
          "ClientId": "ClientId4"
        },
        {
          "AppointmentId": 196,
          "AppointmentGenderPreference": "Male",
          "AppointmentStatus": "Booked",
          "ClassId": 140,
          "ClientId": "ClientId4"
        }
      ],
      "Clients": [
        {
          "AppointmentGenderPreference": "Female",
          "BirthDate": "2016-03-13T12:52:32.123Z",
          "Country": "Country4",
          "CreationDate": "2016-03-13T12:52:32.123Z",
          "CustomClientFields": [
            {
              "Value": "Value6",
              "Id": 112,
              "DataType": "DataType2",
              "Name": "Name8"
            },
            {
              "Value": "Value6",
              "Id": 112,
              "DataType": "DataType2",
              "Name": "Name8"
            }
          ]
        }
      ],
      "Location": {
        "AdditionalImageURLs": [
          "AdditionalImageURLs4"
        ],
        "Address": "Address2",
        "Address2": "Address24",
        "Amenities": [
          {
            "Id": 214,
            "Name": "Name8"
          },
          {
            "Id": 214,
            "Name": "Name8"
          },
          {
            "Id": 214,
            "Name": "Name8"
          }
        ],
        "BusinessDescription": "BusinessDescription8"
      },
      "Resource": {
        "Id": 22,
        "Name": "Name6"
      }
    },
    {
      "ClassScheduleId": 50,
      "Visits": [
        {
          "AppointmentId": 196,
          "AppointmentGenderPreference": "Male",
          "AppointmentStatus": "Booked",
          "ClassId": 140,
          "ClientId": "ClientId4"
        },
        {
          "AppointmentId": 196,
          "AppointmentGenderPreference": "Male",
          "AppointmentStatus": "Booked",
          "ClassId": 140,
          "ClientId": "ClientId4"
        }
      ],
      "Clients": [
        {
          "AppointmentGenderPreference": "Female",
          "BirthDate": "2016-03-13T12:52:32.123Z",
          "Country": "Country4",
          "CreationDate": "2016-03-13T12:52:32.123Z",
          "CustomClientFields": [
            {
              "Value": "Value6",
              "Id": 112,
              "DataType": "DataType2",
              "Name": "Name8"
            },
            {
              "Value": "Value6",
              "Id": 112,
              "DataType": "DataType2",
              "Name": "Name8"
            }
          ]
        }
      ],
      "Location": {
        "AdditionalImageURLs": [
          "AdditionalImageURLs4"
        ],
        "Address": "Address2",
        "Address2": "Address24",
        "Amenities": [
          {
            "Id": 214,
            "Name": "Name8"
          },
          {
            "Id": 214,
            "Name": "Name8"
          },
          {
            "Id": 214,
            "Name": "Name8"
          }
        ],
        "BusinessDescription": "BusinessDescription8"
      },
      "Resource": {
        "Id": 22,
        "Name": "Name6"
      }
    },
    {
      "ClassScheduleId": 50,
      "Visits": [
        {
          "AppointmentId": 196,
          "AppointmentGenderPreference": "Male",
          "AppointmentStatus": "Booked",
          "ClassId": 140,
          "ClientId": "ClientId4"
        },
        {
          "AppointmentId": 196,
          "AppointmentGenderPreference": "Male",
          "AppointmentStatus": "Booked",
          "ClassId": 140,
          "ClientId": "ClientId4"
        }
      ],
      "Clients": [
        {
          "AppointmentGenderPreference": "Female",
          "BirthDate": "2016-03-13T12:52:32.123Z",
          "Country": "Country4",
          "CreationDate": "2016-03-13T12:52:32.123Z",
          "CustomClientFields": [
            {
              "Value": "Value6",
              "Id": 112,
              "DataType": "DataType2",
              "Name": "Name8"
            },
            {
              "Value": "Value6",
              "Id": 112,
              "DataType": "DataType2",
              "Name": "Name8"
            }
          ]
        }
      ],
      "Location": {
        "AdditionalImageURLs": [
          "AdditionalImageURLs4"
        ],
        "Address": "Address2",
        "Address2": "Address24",
        "Amenities": [
          {
            "Id": 214,
            "Name": "Name8"
          },
          {
            "Id": 214,
            "Name": "Name8"
          },
          {
            "Id": 214,
            "Name": "Name8"
          }
        ],
        "BusinessDescription": "BusinessDescription8"
      },
      "Resource": {
        "Id": 22,
        "Name": "Name6"
      }
    }
  ],
  "Clients": [
    {
      "AppointmentGenderPreference": "Female",
      "BirthDate": "2016-03-13T12:52:32.123Z",
      "Country": "Country4",
      "CreationDate": "2016-03-13T12:52:32.123Z",
      "CustomClientFields": [
        {
          "Value": "Value6",
          "Id": 112,
          "DataType": "DataType2",
          "Name": "Name8"
        },
        {
          "Value": "Value6",
          "Id": 112,
          "DataType": "DataType2",
          "Name": "Name8"
        }
      ]
    },
    {
      "AppointmentGenderPreference": "Female",
      "BirthDate": "2016-03-13T12:52:32.123Z",
      "Country": "Country4",
      "CreationDate": "2016-03-13T12:52:32.123Z",
      "CustomClientFields": [
        {
          "Value": "Value6",
          "Id": 112,
          "DataType": "DataType2",
          "Name": "Name8"
        },
        {
          "Value": "Value6",
          "Id": 112,
          "DataType": "DataType2",
          "Name": "Name8"
        }
      ]
    }
  ],
  "Course": {
    "Id": 0,
    "Name": "Name6",
    "Description": "Description0",
    "Notes": "Notes2",
    "StartDate": "2016-03-13T12:52:32.123Z"
  },
  "SemesterId": 22,
  "IsAvailable": false
}
```

