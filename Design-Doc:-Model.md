## Database Schema

https://github.com/dstults/teachersFirst/wiki/Database-Schema

## Database entry-point
- One shared database uplink for entire controller stack
- Should be load-balanced if necessary, AWS RDS does this automatically and a single internal entry is all you need
- Entry link is set in config file for security purposes

## Database Queries
- DAO Interface for DB-stored data types
- Individualized DAO objects handle unique processes and unique info
- Shared SQLutil handles tail end of most processes

## Connections
- Established every query, must verify token at very least for 99% of queries.
- Maintained for entire query, closed at end
