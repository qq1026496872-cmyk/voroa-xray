# voroa-xray

Fleet Docker image for Voroa (Mumbai, free tier). VLESS+WebSocket behind Voroa's HTTPS edge.

Deploy: connect this repo in Voroa, Dockerfile runtime. Set env vars in the Voroa dashboard:
- PROTOCOL=vless-ws
- UUID=<your VLESS UUID>
- WS_PATH=<your WebSocket path, e.g. /vo-xxxx>

Container listens on $PORT (Voroa injects 3000). Public URL: https://<service>.getvoroa.com (or custom domain).
