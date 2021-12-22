# List of Tasks
1. Check with Sairaj, and get the data send to cloud fixed
2. Work under guidance of Vivek, and get the voting part imported in CC tool (Check with Sairaj Mote too)
3. Give details of Article voting technical system to Vivek, and enable economic system
4. Finish article rating system
5. Put Github pages in RanchiMall Github for Merkle Tree, and Standard Operations

# Notes

  - Everything is FLO Address
  - Admin of the application
  - Subadmin of the application
  - Location where cloud stores General Data
  - Location where cloud stores Object Data

# Decentralized Voting

- Voting count should be done by client themselves. Create another generalData with "type" voteCount which will be done by the client themselves if the vectorclock difference between last vote and last vote count is more than 5 minutes or so

- For fraud prevention, clients should use multiple vote count messages and trust what at least 51% of users are saying about vote count

- One subadmin must do a backup count once every 7 days to prevent data deletion if no user logs in for 7 days