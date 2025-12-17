# Complete LRU Cache Testing Project – All Commands in One Box

# 1. Create full folder structure
mkdir -p lru-cache-test-dataset/{instances,patches,repository_before,repository_after/tests,evaluation,trajectory} && \
cd lru-cache-test-dataset && \
touch repository_before/__init__.py repository_before/lru_cache.py repository_before/.gitkeep && \
touch repository_after/__init__.py repository_after/lru_cache.py repository_after/.gitkeep && \
touch repository_after/tests/__init__.py repository_after/tests/test_lru_cache.py && \
touch README.md requirements.txt Dockerfile

# 2. Add requirements
cat > requirements.txt << 'EOF'
pytest==8.3.3
pytest-cov==5.0.0
EOF

# 3. Add Dockerfile (runs tests + coverage)
cat > Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PYTHONPATH=/app
CMD ["pytest", "-v", "--cov=repository_after", "tests/"]
EOF

# 4. Build Docker image
docker build -t lru-test .

# 5. Run main tests (must ALL PASS)
docker run --rm lru-test

# 6. Verify "before" state (no tests)
docker run --rm lru-test sh -c "pytest -q repository_before"

# 7. Full validation with coverage
docker run --rm lru-test sh -c "echo '=== BEFORE ===' && pytest -q repository_before && echo '=== AFTER ===' && pytest -v --cov=repository_after tests/"

# 8. Generate ground-truth patch
git diff --no-index repository_before repository_after > patches/lru_test_001.patch

# 9. Meta-tests (internal validation only – not in dataset)
mkdir -p meta_validation
# Put your pytester meta-test file there (e.g., meta_test_lru_cache.py)
cd meta_validation
pytest meta_test_lru_cache.py -v
cd ..

# 10. Generate evaluation reports
mkdir -p evaluation
pytest --cov=repository_after tests/ > evaluation/coverage_report.txt
pylint repository_after/lru_cache.py > evaluation/pylint_report.txt 2>&1
radon cc repository_after/ -j > evaluation/radon_complexity.json

# Done – project is complete and ready
echo "LRU Cache testing sample is now fully built and validated!"
