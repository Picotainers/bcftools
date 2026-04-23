# bcftools
Source-built `bcftools` container for variant calling, filtering, querying, and manipulating VCF/BCF files.

## Quick Usage
```bash
docker run --rm docker.io/picotainers/bcftools --help
```

## Usage
Show help:
```bash
docker run --rm docker.io/picotainers/bcftools --help
```

Show version:
```bash
docker run --rm docker.io/picotainers/bcftools --version
```

View variant records from a VCF file:
```bash
docker run --rm -v "$(pwd):/data" docker.io/picotainers/bcftools view -H /data/input.vcf
```

## Building
```bash
docker build -t picotainers/bcftools .
```