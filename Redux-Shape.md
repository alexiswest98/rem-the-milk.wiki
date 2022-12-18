
```javascript
{
  session: {
    user: {
      current user
    }
  },
  groups: {
    group: [get group by id],
    groups: [all groups associated with current user]
  },
  tasks: {
    allTasks: [all tasks for current user],
    listTasks: [all tasks associated with a list ID],
    task: [get one task by ID] 
  },
  lists: {
     lists: [all of current user lists]
     list: [list by list ID]
     groupLists: [all lists associated with a particular group ID]
  },
  follows: {
      Followers: [followers of current user],
      userId: [associated user] (following user)
    },
  specTask: {
    DayTask: [tasks due for the current day],
    TommTask: [tasks due for tomorrow],
    MonthTask: [tasks due this month]
  },
  members: {
    members: [all members of current group]
  }
  users: {
    allUsers: [get all users]
  }
}
```