FROM guillermovillacuratorres/backend1-service:latest
EXPOSE 5001
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:5001/posts || exit 1