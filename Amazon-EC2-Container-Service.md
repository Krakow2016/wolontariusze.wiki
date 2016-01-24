
Korzystając z polecenia [ecs-cli](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_CLI_installation.html) uruchomienie serwisu wymaga wykonania poniższych komend:

1. Konfiguracja klastra oraz danych dostępowych (do uzyskania w panelu IAM konsoli Amazona):
```
ecs-cli configure --cluster wolontariusze --region eu-central-1 --access-key <KLUCZ> --secret-key <SEKRET>
```

2. Utworzenie szablonu CloudFormation (klucz do stworzenia w panelu EC2 konsoli Amazona):
```
ecs-cli up --keypair <NAZWA_KLUCZA> --capability-iam --size 1 --instance-type t2.small
```

3. Deployment do EC2 Container Service:
```
ecs-cli compose --file config/aws-compose.yml up
```