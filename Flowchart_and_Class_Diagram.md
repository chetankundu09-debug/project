# Flowchart and Class Diagram

## Main application flowchart

```text
             +-------------------+
             |       START       |
             +---------+---------+
                       |
             +---------v---------+
             | Load CSV / JSON   |
             | data files        |
             +---------+---------+
                       |
             +---------v---------+
             | Display main menu |
             +---------+---------+
                       |
             +---------v---------+
             | Read user choice  |
             +---------+---------+
                       |
             +---------v---------+
             | Validate choice   |
             +---------+---------+
                       |
        +--------------+---------------------+
        |              |                     |
   Student option  Room option         Complaint option
        |              |                     |
   Add / View       Check capacity       Register / Search /
                    and allocate         Update / Sort
        |              |                     |
        +--------------+---------------------+
                       |
             +---------v---------+
             | Save changes to   |
             | CSV / JSON        |
             +---------+---------+
                       |
             +---------v---------+
             | Analytics option? |
             +---------+---------+
                       |
             +---------v---------+
             | Pandas + NumPy    |
             | create charts     |
             +---------+---------+
                       |
             +---------v---------+
             | Exit selected?    |
             +----+---------+----+
                  |         |
                 No        Yes
                  |         |
             Main menu   +--v--+
                         | END |
                         +-----+
```

## Class diagram (text representation)

```text
                 +-------------------+
                 |      Room         |
                 +-------------------+
                 | room_no           |
                 | block             |
                 | capacity          |
                 | occupants         |
                 +-------------------+
                 | available_beds()  |
                 | allocate()        |
                 | to_dict()         |
                 +-------------------+

                 +-------------------+
                 |     Student       |
                 +-------------------+
                 | _roll_no          |
                 | _name             |
                 | _course           |
                 | _year             |
                 | _room_no          |
                 +-------------------+
                 | role()            |
                 | to_dict()         |
                 +---------^---------+
                           |
                 +---------+---------+
                 |     UGStudent     |
                 +-------------------+
                 | role() [override] |
                 +-------------------+

                 +-------------------+
                 |    Complaint      |
                 +-------------------+
                 | complaint_id      |
                 | roll_no           |
                 | category          |
                 | priority          |
                 | status            |
                 +-------------------+
                 | response_sla()    |
                 | to_dict()         |
                 +---------^---------+
                           |
                 +---------+---------+
                 |  UrgentComplaint  |
                 +-------------------+
                 | response_sla()    |
                 | [override]        |
                 +-------------------+
```

## Sample dry run: recursive_count()
Input list: `["CMP001", "CMP002", "CMP003"]`

- First call: list has 3 items → return 1 + recursive_count(remaining 2)
- Second call: list has 2 items → return 1 + recursive_count(remaining 1)
- Third call: list has 1 item → return 1 + recursive_count(empty list)
- Base case: empty list → return 0
- Final result: 1 + 1 + 1 + 0 = 3
