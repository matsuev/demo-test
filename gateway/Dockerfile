# Этап 1: Компиляция
FROM golang:1.24.2-alpine AS builder

WORKDIR /app

COPY go.mod ./
COPY main.go ./

RUN go mod tidy

RUN go build -o gateway

# Этап 2: Финальный образ
FROM alpine:3.22

WORKDIR /root/

COPY --from=builder /app/gateway .

EXPOSE 8080

CMD ["./gateway"]
