FROM espressif/idf:v5.5

ENV IDF_TOOLS_PATH=/opt/esp
ENV IDF_PYTHON_ENV_PATH=/opt/esp/python_env/idf5.5_py3.12_env

COPY requirements.txt /tmp/requirements.txt

RUN /opt/esp/python_env/idf5.5_py3.12_env/bin/pip install \
    -r /tmp/requirements.txt \
    --no-deps \
    --no-index \
    2>/dev/null || true && \
    cat > /opt/esp/idf-env.json << 'EOF'
{
    "idfInstalled": {
        "/opt/esp/idf-v5.5": {
            "version": "5.5",
            "path": "/opt/esp/idf",
            "features": ["core"],
            "targets": ["esp32", "esp32s2", "esp32s3", "esp32c3", "esp32c6", "esp32h2", "esp32c2", "esp32c5", "esp32h4", "esp32p4", "esp32c61", "esp32h21"]
        }
    },
    "toolsInstalled": {
        "xtensa-esp-elf-gdb": "16.2_20250324",
        "riscv32-esp-elf-gdb": "16.2_20250324",
        "xtensa-esp-elf": "esp-14.2.0_20241119",
        "riscv32-esp-elf": "esp-14.2.0_20241119",
        "esp32ulp-elf": "2.38_20240113",
        "cmake": "3.30.2",
        "openocd-esp32": "v0.12.0-esp32-20250422",
        "esp-rom-elfs": "20241011"
    }
}
EOF

RUN echo "export IDF_TOOLS_PATH=/opt/esp" >> ~/.bashrc && \
    echo "export IDF_PYTHON_ENV_PATH=/opt/esp/python_env/idf5.5_py3.12_env" >> ~/.bashrc && \
    echo "source /opt/esp/idf/export.sh" >> ~/.bashrc