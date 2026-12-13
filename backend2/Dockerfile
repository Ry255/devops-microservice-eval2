FROM guillermovillacuratorres/backend2-service:latest
EXPOSE 5002
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:5002/users || exit 1