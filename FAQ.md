# FAQ

**Q: The Regular Expression (RegEx) produces different results from GSAK RegEx**

A: GSAKWrapper uses the regular expressions without any option other than default. This means that it is e.g. case sensative by default. If you want case insensative regular expression, you need to define ($i) in your expression.
Regular expressions are not easy for most people, but there are a lot of websites about it.

**Q: The macro for a specific flow does not contain the search blocks I defines.**

A: The macro GSAKWrapper installs for a specific flow is only calling GSAKWrapper with the active (current) database and the desired flow. The execution of the flow is still done by the GSAKWrapper.

**Q: How do I move geocaches to a database**

A: You add the actions 'Copy to database' and 'Delete from database'. The geocaches will first be copied and then deleted.