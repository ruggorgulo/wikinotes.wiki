# Print content of topic

kafka running inside docker container
```
docker exec -t container_name \
  kafka-console-consumer --bootstrap-server localhost:9092 \
  --skip-message-on-error \
  --from-beginning --topic my-topic-name \
  --property print.key=true --property key.separator=" <<<<>>>> "
```
   * `--max-messages 10` to print max 10 messages. If not set, consumption is continual.
   * `--timeout-ms 1000` exit if no message is available for consumption for the 1 sec