# PlacaFlow

**Reconhecimento automático de placas veiculares brasileiras.**
Conecte câmeras IP ou envie imagens; receba as placas lidas pela API REST e por webhooks.

- 🌐 Website: https://placaflow.com.br
- 📚 Documentação: https://placaflow.com.br/docs
- 🔌 API reference: https://placaflow.com.br/docs/api/api-endpoints
- 🤖 For AI assistants (ChatGPT, Claude, Cursor): https://placaflow.com.br/llms-full.txt
- 🎥 Demo: https://placaflow.com.br/demo
- 💻 Exemplos de código: https://github.com/placaflow/exemplos

### Início rápido

```bash
curl "https://placaflow.com.br/api/recognitions?limit=10" \
  -H "Authorization: Bearer $PLACAFLOW_API_KEY"
```

Crie uma chave de API em Dashboard → Chaves de API.

---

**License plate recognition (LPR / ALPR) for Brazilian and Mercosur plates.**
PlacaFlow reads plates from IP cameras (RTSP, RTMP, HLS) in the cloud or from single images, and delivers results through a REST API and webhooks. Used by parking lots, condominiums and fleets in Brazil.
