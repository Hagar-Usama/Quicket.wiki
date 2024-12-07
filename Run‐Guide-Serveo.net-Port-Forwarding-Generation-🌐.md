### Serveo.net Port Forwarding Generation 🌐

To establish a port-forwarding connection with `serveo.net`, follow these steps:

1. **Open your terminal** and enter the following command to start port forwarding:
   ```bash
   ssh -R 80:localhost:3000 serveo.net
   ```

2. **First-time setup:** 
   - The first time you run the command, you'll be prompted to generate a fingerprint for the SSH connection.
   - Type `yes` to proceed.

3. **Obtain the Forwarding Address:**
   - After successfully establishing the connection, you will receive a forwarding address. It will look something like this:
     ```bash
     Forwarding HTTP traffic from https://9657cfb8becc1e051dc626c659d020a7.serveo.net
     ```
   - **Copy** the forwarding address for later use.

4. **Keep the Terminal Open**:
   - **Important:** Keep the terminal open while you're using the application. Closing the terminal will terminate the port forwarding.

---

### Note ⚠️

- The forwarding address provided by `serveo.net` is **not static**. 
  - Each time you generate a new one, you'll need to update the associated configuration variables:
    - `TUNNEL_HOST`
    - `TUNNEL_HOST_IP`
    - **Webhook Configuration** 

Make sure to update these configurations in the `.env` file and in Tito webhook configuration.