# Paket deployment cobalt untuk Hugging Face Spaces (Docker SDK).
# Basis: image resmi cobalt. Hugging Face Spaces memakai port 7860,
# jadi API_PORT diarahkan ke 7860 (default cobalt adalah 9000).
FROM ghcr.io/imputnet/cobalt:latest
ENV API_PORT=7860
EXPOSE 7860
