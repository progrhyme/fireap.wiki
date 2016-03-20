## Consul Kv Datastore

**Fireap** stores its working data on _Consul Kv_.  
All kinds of data appear in the table below:

| path                                    | data type  | description          |
|:--------------------------------------- | ---------- |:-------------------- |
| `fireap/<app>/lock`                     | String     | Task execution lock to avoid multiple execution at the same time |
| `fireap/<app>/nodes/<node>/version`     | String     | Last executed task version on `<node>` |
| `fireap/<app>/nodes/<node>/semaphore`   | Integer    | How many _subscribers_ are acceptable for `<node>` |
| `fireap/<app>/nodes/<node>/update_info` | JSON     | Includes date when last task execution completed and from which host `<node>` "pulled" the update |

