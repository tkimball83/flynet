# flynet

Ansible deployment of BotNATS IRC workers and NATS cluster

## Usage

```sh
make
source venv/bin/activate
ansible-playbook playbooks/flynet/flynats.yml
ansible-playbook playbooks/flynet/flybots.yml
ansible-playbook playbooks/flynet/info.yml
```

## Moving a bot

Change its `flyio_region` in `inventory/flynet.yml` and run `flybots.yml`.
Fly.io cannot move a Machine between regions, so the playbook destroys the
bot's Machine and recreates it in the new region.

## Replacing a NATS node

JetStream remembers every server that ever joined the cluster. A server that
is destroyed stays in the meta group as an offline peer, and with one more
node down the cluster loses quorum. Remove the old server explicitly:

1. Record a stream baseline while all servers are healthy. `/jsz` on one
   server lists only the streams it hosts, so take the union of
   `/jsz?streams=true` from every server, with each stream's replica count.
   Every stream must already be fully placed: leader plus followers equal
   its replica count.
   The union must match the account-wide `nats stream list` and include one
   KV stream for each botnats store (attempts, channels, claims, presence,
   sessions). If the three disagree, resolve that before going on. Add the
   new host, rename its route and advertise
   entries, update the bot `nats_servers`, and run `flynats.yml` and then
   `flybots.yml`.
2. Stop the old Machine, then remove its peer through the `$SYS` account.
   Token auth cannot be combined with account users, so the cluster has no
   system user. Run a temporary non-JetStream server that joins the cluster
   routes with a `$SYS` user, and from it run
   `nats server raft peer-remove <old-server-name>`.
3. Verify before deleting anything:
   - the meta group in `/jsz` on a remaining server lists exactly the
     inventory servers;
   - the union of `/jsz?streams=true` across the remaining servers, and
     `nats stream list`, each show every stream in the baseline, none
     missing;
   - for each of those streams (`nats stream info <stream>`), the
     configured replica count still equals the baseline, and the leader
     plus the listed followers are distinct inventory servers, and their
     number equals the recorded replica count. The follower list leaves out
     the leader, so an R3 stream needs a leader and two followers. Every
     follower must be current and none offline. A stream whose configured
     replica count is right but has fewer live peers is under-replicated
     and fails this check.

   If any check fails, stop and keep the old volume.
4. Destroy the old Machine and its volume, unset its `NATS_ROUTE_*` secret,
   and run `flynats.yml` again to verify the routes.

## Destroy

This permanently deletes both apps and their volumes.

```sh
ansible-playbook playbooks/flynet/destroy.yml
```

## Debugging

```sh
flyctl logs -a <app>
flyctl machine exec <machine-id> -a <app> <command>
flyctl machines list -a <app>
flyctl status -a <app>
```
