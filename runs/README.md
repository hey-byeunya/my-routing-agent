# runs

실험 원본 기록 96개 중 대표 실행 5개만 남겼습니다.

- answer_claude_v1.json · answer_openai_v11.json · answer_openai_base_s2.json
- routing_openai_s7.json · routing_openai_base_s2.json

나머지 실행의 요약(지표 한 줄씩)은 `store/metrics.jsonl`에 모두 남아 있습니다.
`python -m routing_agent.evaluate --name <이름>`으로 다시 돌리면 이 폴더에 같은 형식으로 쌓입니다.
