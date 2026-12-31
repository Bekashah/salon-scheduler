# Salon Appointment Scheduler

A command-line appointment booking app built with Bash and PostgreSQL for freeCodeCamp's Relational Database course.

## Features

- Shows a numbered list of services
- Shows the list again if the choice doesn't exist
- Saves new customers by phone number
- Books an appointment and confirms it

## Database

- `customers`: name and unique phone number
- `services`: the services offered
- `appointments`: links a customer and a service to a time

## How to run

```bash
psql -U postgres < salon.sql
./salon.sh
```

If `./salon.sh` says permission denied, run `chmod +x salon.sh` first.

## What I learned

Creating related tables, querying PostgreSQL from a Bash script, and using functions, loops and conditions.
