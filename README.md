# langchain-customer-service-agent
我构建了一个基于 LangChain + GPT-3.5-turbo 的 ReAct 模式智能客服 Agent。它具备对话记忆能力，能通过自定义工具精准查询模拟订单数据库，并严格遵循 “思考 - 行动 - 观察” 的链式推理逻辑生成回复。目前已完成完整可运行的 Demo 开发，包含环境变量安全配置、订单数据模拟、对话交互循环，开启 verbose 模式后可清晰展示 Agent 的完整决策链路，能自动处理 90% 以上的输出解析错误。
