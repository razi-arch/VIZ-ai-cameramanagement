# ==============================================================================
# VizAI Media Engine - Vision AI Telemetry Worker Dockerfile (YOLOv8)
# Decoupled AI Telemetry service for TM VMS
# Image Version: vizai-vision-worker:0.0.1
# ==============================================================================

FROM python:3.11-slim-bookworm

WORKDIR /app

# Install Python dependencies (using headless OpenCV to eliminate GUI library requirements)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Pre-download YOLOv8n weights into image layer to avoid cold-start runtime download
RUN python -c "from ultralytics import YOLO; YOLO('yolov8n.pt')"

# Copy application script
COPY vision_worker.py .

# Expose WebSocket telemetry port
EXPOSE 8765

# Default environment configuration
ENV RTSP_URL="rtsp://mediamtx-pbt-a:8554/cam1_main"
ENV WS_PORT=8765
ENV MODEL_NAME="yolov8n.pt"
ENV IMGSZ=480
ENV CONF_THRESH=0.35

CMD ["python", "vision_worker.py"]
