FROM golang:1.27.3-alpine AS build

WORKDIR /src

COPY . .

RUN CGO_ENABLED=0 go build -o /gin-demo-server -ldflags="-s -w" cmd/gin-demo-server/main.go

FROM scratch

COPY --from=build /gin-demo-server /gin-demo-server

USER 65532:65532

EXPOSE 8080

ENTRYPOINT ["/gin-demo-server"]
