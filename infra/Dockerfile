# Build
FROM golang:1.24 AS build
WORKDIR /app
COPY go.mod ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o api ./cmd/api

# Run
FROM gcr.io/distroless/base-debian12
WORKDIR /app
COPY --from=build /app/api /app/api
ENV SERVER_ADDR=:8080
EXPOSE 8080
ENTRYPOINT ["/app/api"]
