Nosso projeto x Arquitetura hexagonal

Nosso projeto não está seguindo o modelo hexagonal à risca, o que falta para ele estar 100% aderente?

Faltam Portas de Entrada: 
Controllers chamam classes concretas da aplicação.

Aplicação acoplada ao Web/Spring: 
Uso de @Service, ResponseStatusException e retorno de DTOs REST dentro da aplicação.

Domínio com JPA/anotações: 
Entidades do domínio conhecem @Entity, etc.

Repositório no domínio: 
Deveria ser porta de saída da aplicação, com adapter na infraestrutura.

Mapeamento misturado:
Conversões DTO, domínio feitas na aplicação; deveriam ocorrer nos adaptadores.
O que adicionar?

1- Criar Portas de Entrada (application.port.in): interfaces de casos de uso (ex.: RegisterUserUseCase, LoginWithPasswordUseCase).

2- Isolar Portas de Saída (application.port.out): UserRepositoryPort, TokenService, PasswordHasher, etc.

3- Limpar o Domínio: remover JPA/anotações; criar User “puro” + VOs (Email, PasswordHash) e, se preciso, serviços de domínio (PasswordPolicy).

4- Adaptadores:
Entrada (REST): controllers recebem DTO  mapeiam para Command  chamam input port  mapeiam Result  DTO; tratam exceções  HTTP.
Saída (JPA/Segurança): UserRepositoryAdapter (JPA) implementa UserRepositoryPort; JwtTokenService implementa TokenService; BcryptPasswordHasher implementa PasswordHasher.

5- Configuração/Wiring: criar @Configuration com @Bean para montar use cases (opcional remover @Service da aplicação).

6- Qualidade: testes unitários de casos de uso (ports mockados) + ArchUnit para bloquear dependências proibidas (domínio não conhece spring/jakarta.persistence/web).

Questões extras:
1. O objetivo central da Arquitetura Hexagonal é:
C) Manter o domínio independente de infraestrutura
 
2. Em “Ports & Adapters”, Input Ports representam:
B) Interfaces que expõem casos de uso do aplicativo
 
3. Output Ports são:
A) Interfaces usadas pelo domínio/aplicação para falar com o “mundo externo”

4. Onde não devem aparecer anotações de framework (ex.: @Entity, @RestController)?
B) Domínio
 
5. Trocar REST por gRPC sem tocar na regra de negócio é possível porque:
C) A UI é um adaptador de entrada plugado em uma porta de entrada
 
6. Qual é um anti-padrão em Hexagonal?
B) Domínio anêmico e serviços de aplicação gordos com toda a regra
 
7. Qual benefício direto da Hexagonal?
B) Substituir infraestrutura com menor impacto no domínio

 
8. Marque os itens como verdadeiro ou falso, justificando brevemente sua resposta:
[ F] Domínio pode depender de JPA desde que use apenas @Entity.
[ V] Input Ports expõem casos de uso; Output Ports modelam dependências externas.
[ F] Adaptadores conhecem detalhes do domínio e podem validar regras complexas.
[ V] Controllers devem falar com o caso de uso (input port), não diretamente com repositórios.
[ F] Trocar o banco (JPA → JDBC) deve exigir mudanças extensas no domínio.
 
9. Explique a diferença entre Port e Adapter
Porta = interface; 
Adaptador = implementação concreta da porta.
