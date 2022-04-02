# Slices of State

## State
* state {
   * server: {}
   * channels: {}
   * messages: {}
   * users: {}
* }

 state: {
   sessions: {},
   servers: {},
       
}


---> state.servers 
 servers {
    id: {},
    all_servers: [],
}


---> state.servers[id]
 servers[id] = {
   id: Number,
   name: string,
   icon: string,
   channels: {}
}

---> state.servers[id].channels
 channels = {
   id: {}
   
}

---> state.servers[id].channels[id]
  channels[id] = {
    id: Number,
    server_id: Number,
    message:
}
