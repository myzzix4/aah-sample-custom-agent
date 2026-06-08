# Sample #4 — Custom Agent Only

| 차원 | 선택 |
|---|---|
| **UI** | ❌ 없음 |
| **Agent** | ✅ 직접 개발 (boto3 + Anthropic native tool_use) |

가장 단순한 시나리오. UI 없이 단일 AgentCore Runtime 컨테이너.
배포 후 ARN 으로 외부 시스템 (Lambda / CLI / 다른 백엔드) 에서 invoke_agent_runtime 호출.

## 배포

`/develop/code-deploy` → 샘플 #4 카드 → 배포 (~4분, agent 1개만).

## 외부 호출 sample

\`\`\`python
import boto3, json
ac = boto3.client("bedrock-agentcore", region_name="us-east-1")
r = ac.invoke_agent_runtime(
    agentRuntimeArn="arn:aws:bedrock-agentcore:...:runtime/...",
    payload=json.dumps({"input":"약관 검색해줘"}).encode(),
    contentType="application/json", accept="application/json",
)
print(r["response"].read().decode())
\`\`\`
