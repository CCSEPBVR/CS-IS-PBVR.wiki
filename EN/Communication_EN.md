# Communication
Communication is a panel that provides server connection settings, visualization mode settings, sampling settings, specification of various parameter files, and chat/share features.  
<p align="center">
    <img src="img/Communication/01.png" width="35%">
</p>

---

## Settings
### Connection
- **Address**
  - Sets the WebSocket address of the destination server  
  - Example: `ws://127.0.0.1:60000`
- **Connect**
  - Connects to the server
- **Disconnect**
  - Disconnects from the server
- **ID**
  - Displays the User ID assigned after Settings Apply
- **Is Operator**
  - Displays whether the user has operation privileges  
  - If true, the user has operation privileges
---

### Visualization Mode
- **Local Viz**
  - Selects the mode to perform visualization in the local environment
- **Remote Viz (Client/Server)**
  - Selects the client-server mode to perform visualization by communicating with a remote PC server
- **Remote Viz (In-Situ)**
  - Selects the mode to perform In-Situ visualization  
  - In In-Situ, specifying volume data and transfer function files is not required
---

### Sampling
- **Uniform**
  - Selects uniform sampling
- **Metropolis**
  - Selects Metropolis sampling
- **Rejection**
  - Selects rejection sampling
---

### File Paths
- **Volume Data File Path**
  - Specifies the volume data file  
  - Supported extensions: `.pfi` `.pfl`
- **Transfer Function File Path**
  - Specifies the transfer function file  
  - Supported extension: `.json`
  - Convert legacy `.tfe` files to JSON before selecting them; see [Converting Legacy tfe Files](TransferFunctionEditor_EN#converting-legacy-tfe-files)
- **Browse (Volume Data)**
  - Selects a volume data file
- **Browse (Transfer Function)**
  - Selects a transfer function file
- **Settings Apply**
  - Sends the selected mode, sampling method, and file paths to the server and applies the settings
---

### Operation Privileges
- **Transfer Operator ID**
  - Enter the User ID to which you want to transfer operation privileges
- **Transfer Operator Apply**
  - Transfers operation privileges to the specified User ID  
  - Cannot be executed if you do not have operation privileges
---

### Chat
- **Chat**
  - Enter a chat message  
  - Press Enter to send
- **Chat Log**
  - Displays received chat messages and join/leave messages
---

### Sharing
<p align="center">
    <img src="img/Communication/02.png" width="35%">
</p>

- **Share View**
  - Shares the current viewpoint (view) with other users
- **Share List**
  - Displays a list of shared views  
  - Double-click to move to that view
