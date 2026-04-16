# 📘 Miniguia de Estudos com IA: Cache em Aplicações Java com Spring Boot

## 🧠 Contexto e Objetivo

Este projeto tem como objetivo consolidar o entendimento sobre **cache em aplicações backend Java utilizando Spring Boot**, explorando conceitos de performance, redução de latência e boas práticas de arquitetura.

O estudo foi conduzido com apoio de Inteligência Artificial (NotebookLM), utilizando uma abordagem ativa baseada em perguntas, testes de prompts e curadoria de conteúdo.

### 🎯 Objetivos de aprendizado

- Entender o conceito de cache e sua importância
- Aprender como implementar cache com Spring Boot
- Explorar estratégias como Cache Aside e TTL
- Compreender o uso de Redis como cache distribuído
- Melhorar a performance de APIs REST

---

## 📚 Curadoria de Fontes

As seguintes fontes foram utilizadas no NotebookLM:

1. https://docs.spring.io/spring-boot/docs/current/reference/html/io.html#io.caching
2. https://www.baeldung.com/spring-cache-tutorial
3. https://redis.io/docs/manual/
4. https://martinfowler.com/bliki/CacheAside.html

---

## 🧪 Engenharia de Prompts e Aprendizado

### 🔹 Prompt inicial (genérico)
> "Explique o que é cache"

📉 Problema:
- Resposta muito superficial
- Sem contexto prático

---

### 🔹 Prompt melhorado
> "Explique o que é cache em aplicações backend Java com exemplo prático usando Spring Boot"

📈 Resultado:
- Explicação mais direcionada
- Inclusão de exemplos reais

---

### 🔹 Prompt avançado
> "Explique cache aside, TTL e como implementar cache com Redis no Spring Boot, incluindo exemplo de código"

📈 Resultado:
- Resposta completa
- Conceitos + prática + arquitetura

---

### ⚠️ Dificuldades encontradas

- Respostas genéricas quando o prompt era vago
- Necessidade de especificar contexto (Java + Spring)
- Melhor resultado ao pedir exemplos práticos

---

## 📖 Miniguia de Estudo

### 📌 O que é Cache?

Cache é uma técnica utilizada para armazenar dados temporariamente com o objetivo de reduzir o tempo de resposta de uma aplicação.

---

### 📌 Benefícios do Cache

- Redução de latência
- Menor carga no banco de dados
- Melhoria de performance
- Escalabilidade

---

### 📌 Estratégia: Cache Aside

- Aplicação consulta o cache
- Se não encontrar, busca no banco
- Salva no cache para futuras requisições

---

### 📌 TTL (Time To Live)

Tempo de vida do dado em cache antes de ser invalidado automaticamente.

---

## 🧩 Exemplo Prático com Spring Boot

```java
@Service
public class ProdutoService {

    @Cacheable("produtos")
    public Produto buscarProduto(Long id) {
        System.out.println("Buscando no banco...");
        return repository.findById(id).orElseThrow();
    }
}