# 🏨 Hotel Nebula — Banco de Dados Não Relacional

Projeto acadêmico de modelagem e implementação de banco de dados não relacional (MongoDB) para uma rede hoteleira fictícia. O sistema organiza digitalmente as operações do Hotel Nebula: reservas, hospedagens, serviços, pagamentos, avaliações de clientes e gestão de quartos.

---

## 📁 Estrutura do Repositório

```
Hotel-Nebula/
├── hospedes.json         # Coleção de hóspedes
├── quartos.json          # Coleção de quartos e características
├── reservas.json         # Coleção de reservas
├── hospedagens.json      # Coleção de hospedagens (check-in/check-out)
├── profissionais.json    # Coleção de funcionários
└── README.md
```

---

## 🗂️ Coleções e Modelagem

O banco é composto por **5 coleções principais**, com uso intencional de documentos embutidos e referências:

| Coleção | Descrição |
|---|---|
| `hospedes` | Dados cadastrais dos hóspedes |
| `quartos` | Informações dos quartos, comodidades e tipo |
| `reservas` | Reservas com referência ao hóspede e ao quarto |
| `hospedagens` | Registro de check-in/check-out com serviços consumidos e pagamentos embutidos |
| `profissionais` | Dados dos funcionários do hotel |

### Decisões de Modelagem

- **Reservas** guardam uma referência ao `_id` do hóspede (evita duplicação e facilita atualizações cadastrais), mas embutem um snapshot com nome e contato no momento da reserva para rastreabilidade histórica.
- **Hospedagens** embutem os serviços consumidos e o pagamento diretamente no documento, pois esses dados são imutáveis após o checkout — evitar joins melhora a performance de leitura.
- **Avaliações/feedbacks** ficam embutidas dentro do documento de hospedagem, já que estão diretamente ligadas àquela estadia específica.
- **Quartos** são documentos independentes com array de comodidades (`amenities`), permitindo consultas por características específicas (ex: `"vista para o mar"`, `"banheira"`).
