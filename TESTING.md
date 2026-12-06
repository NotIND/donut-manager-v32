# Verification — 3.2

- 63/63 automated Node tests passed (Node 22.16.0): existing mocked protocol, controller and HTTP tests, actual local Unix-socket RPC, namespace proof match/mismatch/ownership checks, and simulated dashboard navigation.
- Python VPN broker validation checks passed. JavaScript syntax and shell syntax checked.
- The previous 3.1 namespace correction was reported working by the user on their existing VPS; the correction is bundled in the 3.2 systemd worker template and installed helper.
- Not live-tested here: clean apt/npm install, Node 24 runtime installation, systemd/iptables/namespace lifecycle, uninstall on an actual VPS, browser rendering, live Java/Bedrock sessions, provider credentials or 25 concurrent connections. No root networking privileges or live server test accounts are available in this environment.
- Existing JS RakNet Bedrock backend and chat serialization fix retained; any locally applied native backend is not carried into a clean install.
- Five distinct public IPs remain a manual check; limits are per slot. No claim of uninterrupted availability.
