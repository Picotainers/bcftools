# bcftools
Source-built `bcftools` container for variant calling, filtering, querying, and manipulating VCF/BCF files.

## Quick Usage
```bash
docker run --rm docker.io/picotainers/bcftools:latest --help
```

## Usage
Show help:
```bash
docker run --rm docker.io/picotainers/bcftools:latest --help
```

Show version:
```bash
docker run --rm docker.io/picotainers/bcftools:latest --version
```

View variant records from a VCF file:
```bash
docker run --rm -v "$(pwd):/data" docker.io/picotainers/bcftools:latest view -H /data/input.vcf
```

## Building
```bash
docker build -t docker.io/picotainers/bcftools:latest .
```
