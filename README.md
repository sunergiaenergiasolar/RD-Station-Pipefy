require('dotenv').config();
const express = require('express');
const { request, gql } = require('graphql-request');

const app = express();
app.use(express.json({ limit: '10mb' }));

const PIPEFY_TOKEN = process.env.PIPEFY_TOKEN;
const PIPEFY_PIPE_ID = process.env.PIPEFY_PIPE_ID; // Ex: 305123456

// Função para criar card no Pipefy (já com todos os campos da Sunergia)
async function createSunergiaCard(lead) {
  const payload = lead.conversion?.payload ? JSON.parse(lead.conversion.payload) : {};

  const mutation = gql`
    mutation createCard($input: CreateCardInput!) {
      createCard(input: $input) {
        card { id title }
      }
    }
  `;

  const variables = {
    input: {
      pipe_id: parseInt(PIPEFY_PIPE_ID),
      title: lead.name || lead.email || "Lead Sunergia",
      fields_attributes: [
        { field_id: "email", value: lead.email },
        { field_id: "nome_completo", value: lead.name || "" },
        { field_id: "telefone", value: lead.mobile_phone || lead.personal_phone || "" },
        { field_id: "cidade_estado", value: lead.city || lead.state || "" },
        { field_id: "identificador_conversao", value: lead.conversion?.identifier || "" },
        { field_id: "url_da_conversao", value: lead.conversion?.url || "" },
        { field_id: "origem", value: lead.traffic_source || "" },
        { field_id: "consumo_mensal_kwh", value: payload.consumo || payload["Consumo Mensal de Energia (kWh) *"] || "" },
        { field_id: "valor_da_conta", value: payload.valor || payload.valor_conta || payload["Valor Médio da Conta de Energia (R$) *"] || "" },
        { field_id: "tipo_residencia", value: payload.tipo_residencia || "" },
        { field_id: "area_telhado_m2", value: payload.area_telhado || "" },
        { field_id: "interesse_em_backup", value: payload["Interesse em Sistema de Backup? *"] || "" },
        { field_id: "tipo_de_instalacao", value: payload["Tipo de Instalação *"] || "" },
        { field_id: "payload_completo_json", value: JSON.stringify(payload) }
      ]
    }
  };

  return await request('https://api.pipefy.com/graphql', mutation, variables, {
    Authorization: `Bearer ${PIPEFY_TOKEN}`
  });
}

// Webhook principal do RD Station
app.post('/webhook/rd-sunergia', async (req, res) => {
  const lead = req.body;

  // Filtra apenas os identificadores que você quer (Sunergia)
  const identificadoresValidos = [
    "Calculadora de Kit de Energia Solar Residencial",
    "Calculadora Energia Solar Empresas",
    "Calculadora de Kits Solares Híbridos",
    "solicitacao-whatsapp-site"
  ];

  if (!identificadoresValidos.includes(lead.conversion?.identifier)) {
    return res.status(200).send("Ignorado (não é Sunergia)");
  }

  try {
    await createSunergiaCard(lead);
    console.log("Card criado no Pipefy →", lead.email, lead.conversion?.identifier);
    res.status(200).send("OK - Card criado com sucesso");
  } catch (error) {
    console.error("Erro ao criar card:", error.response?.data || error.message);
    res.status(500).send("Erro interno");
  }
});

app.get('/', (req, res) => res.send('Integração Sunergia RD → Pipefy ATIVA'));

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Servidor rodando na porta ${PORT}`));
