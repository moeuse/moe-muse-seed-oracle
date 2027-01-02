FROM python:3.12-slim
WORKDIR /oracle
COPY moe-muse-seed-oracle.zip README.md progress.json ./
RUN python3 -c "import zipfile; zipfile.ZipFile('moe-muse-seed-oracle.zip').extractall('.')"
CMD ["sh", "-c", "find . -name harness.py -print -exec python3 {} --help \\; | head -n 100"]
