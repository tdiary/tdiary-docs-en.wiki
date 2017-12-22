This plugin produces a calender. By default settings Japanese characters are displayed, so when using this in English environment, you may want to change the parameters. For example, write as follows in the header of the footer.

`<%=calendar2 (days_format = "SMTWTFS".split(//), nav_format = ["Prev", "%d<br>`%d", "Next"], show_todo = nil) %>
