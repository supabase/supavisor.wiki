The workflow of parameter status packets is as follows:
- During initialization, `ClientHandler` receives default parameter status packets from the `Supavisor.subscribe_global` function.
- `DbHandler` forwards all parameter status packets from the tenant's database to `Manager`.
- `ClientHandler` waits for up to 10 seconds to receive parameter status from `Manager`. If no packets are received within this time, it sends a "stub" packet to the client with the server version stored in the tenant's record.
- When `Manager` receives packets from `DbHandler`, it compares the values with those in the `default_parameter_status` column. If they are different, it updates them and sends a message to all of the tenant's clients to stop the connection.