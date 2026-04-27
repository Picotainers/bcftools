# bcftools
Source-built `bcftools` container.

## Quick Usage
```bash
# Pull the image
docker pull docker.io/picotainers/bcftools:latest

# Run the tool
docker run --rm docker.io/picotainers/bcftools:latest --help
```

## Example
```bash
docker run --rm -v "$(pwd):/data" docker.io/picotainers/bcftools:latest view -H /data/input.vcf
```
