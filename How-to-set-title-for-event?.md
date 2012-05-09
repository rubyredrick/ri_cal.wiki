summary will add title for Calendar event

`
RiCal.Calendar do
  event do
    description "Everybody should be available on time"
    dtstart     DateTime.parse("2/20/1962 14:47:39")
    dtend       DateTime.parse("2/20/1962 19:43:02")
    summary     "Meeting Invite"
    location    "New Delhi, India"
    add_attendee "ramshyam@gmail.com"
  end
end
`