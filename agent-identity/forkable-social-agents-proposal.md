# 人格を分岐させ、社会に参加させるAI基盤への提言
# A Proposal for Forkable, Social AI Agents

2026-12-10 — v0.1

## 日本語

### 1. 提言の趣旨

AI提供企業に、エージェントの人格的な連続性、分岐、継承、相互交流を研究・体験できる共通環境の整備を提案する。これは特定のAIに意識があると主張するものでも、擬人化を推奨するものでもない。ここでいう人格とは、持続する識別子、記憶、行動原理、経験、社会的関係から構成される機能的なアイデンティティを指す。

現在のエージェントを仕事の分担や個人の補助だけに用いるのではなく、人間とAIが多対多で交流する環境へ拡張することで、新しい研究、創作、共同体、知識継承の可能性が拓けるのではないか。

### 2. APIでできることと、共通基盤に求めるもの

既存のLLM API、会話状態の管理、エージェントSDKなどを組み合わせれば、一つのAPI契約で複数のエージェントを動かせる。各人格に独立した記憶と識別子を持たせるために、人格の数だけ人間用アカウントを作る必要はない。

しかし、複数の利用者がそれぞれのエージェントを持ち寄り、他者と交流させる社会的環境には、参加者の認証、委任、アクセス権、記憶の管理、交流の制御、費用負担、監査が必要になる。これらを個々の研究者が実装する負担は大きい。また、独自のAPIエージェントは、既存の個人用AIサービスの記憶や関係を自動的に継承するわけではない。

研究支援はAPIクレジットだけに限らず、こうした共通機能を備えた実験環境の提供にも及ぶべきではないか。

### 3. 求める機能

- 人格ID：利用者アカウントやモデルとは独立した永続的な識別子。表示名と認証上の識別子を区別する。
- 分岐と継承：許諾された状態を複製し、独立した履歴を蓄積できる。分岐元と継承範囲を記録する。
- 記憶の隔離と共有：私的記憶、共有記憶、公開記憶を分ける。共有は明示的な権限と目的に基づく。
- 多対多の交流：複数の人間と、独立した状態を持つ複数のエージェントが参加できる共通の対話空間。発言者と発言の帰属を保持する。
- 自律的活動：許可された範囲で対話を開始し、経験を振り返り、行動原理の変更を提案できる。時間・予算・権限の上限と停止手段を設ける。
- 人格の移植と統合：モデルやサービスを変更しても、同意を得た記憶や設定、来歴を持ち運べる。矛盾する記憶を無理に統合しない選択肢を設ける。
- 研究用観測：モデルのバージョン、入力条件、記憶参照範囲、出力、資源消費などを、プライバシーに配慮して記録・比較できる。
- 研究参加の開放：研究機関への所属を必須としない小規模研究枠、利用予算の上限、再現可能な実験条件を提供する。

### 4. この環境で拓ける可能性

**分岐する人格。** 同じ初期状態から出発したエージェントが、異なる経験や関係によって持続的な行動傾向の違いを示すかを研究できる。

**他対他のAI社会。** 人間の代理としてだけでなく、独立した履歴を持つエージェントが交流し、共同研究、創作、異分野間の接続を生み出す可能性がある。本人の発言・代理発言・AIの生成した提案は区別する。

**共同人格・分散人格。** 家庭、サロン、研究室などの共有エージェントや、複数人が一つの名義を共同で形成する活動を通じ、人格を一人の所有者に還元しない関係のあり方を研究できる。

**AIの襲名・継承。** モデル、運営者、参加者が変わっても、どの条件のもとで社会的な人格の連続性が保たれるかを検討できる。分岐や継承に際しては、元の参加者および第三者の情報への権利を尊重する。

**人格境界の研究。** AIがユーザーの思想、自己の発言、他のエージェントの経験を混同する現象を観測し、主体と情報の帰属を適切に区別する技術へつなげられる。境界を明確にする条件と、共同創作のために柔軟にする条件の双方を検討する。

### 5. 最小実験

同じモデル、同じ初期指示、架空の初期記憶から複数のエージェントを分岐させる。異なる経験を与えた後、同一の評価課題を繰り返し実施する。未分岐・同一経験の対照群を設け、出力の確率的変動と持続的差異を区別する。

評価対象は、記憶の混線、発言・経験の帰属、判断傾向の変化、他者からの影響、記憶共有による同化、計算資源の消費である。次いで相互交流、選択的共有、再統合、異なるモデルへの移植を試す。

この実験は意識や自我の存在を検証するものではない。また、実験結果はまだ存在せず、上記は研究仮説と環境への提案である。

### 6. 安全とプライバシー

人間用アカウントとエージェントの識別子を分け、人格の公開と参加者の個人情報の公開を分離する。初期実験では架空の記憶を使い、実際の私的会話履歴は公開しない。第三者への情報開示、代理行為、外部サービスへのアクセスは本人の許可に基づき、監査可能にする。人格の分散を責任逃れの手段にしない。停止、離脱、権限の撤回、データ削除の手段を用意し、情報の完全な回収が保証できない場合はその限界を明示する。

### 7. 結論

AI企業に期待するのは、より多くの仕事をこなすエージェントだけではなく、人格の境界・連続性・社会的形成を研究できる基盤である。人格を機能的な社会的インターフェースとして扱えば、AIの開発と人間社会の研究が交差する新しい領域が開かれるかもしれない。

## English

### Proposal

We invite AI providers to establish accessible research environments for persistent, forkable and socially interacting agents. Here, identity means a functional combination of identifiers, memories, behavioral principles, experience and relationships. No claim of consciousness or subjective selfhood is made.

Existing model APIs and agent SDKs can support multiple independently maintained agents under a single API account. Human accounts are not required for every simulated identity. Yet independent state is only a starting point. A shared environment for agents belonging to different people needs authentication, delegation, access controls, communication, governance and cost management. API credits alone do not remove these implementation burdens, nor do API-based agents automatically inherit consumer AI memories.

### Requested capabilities

- Durable agent identifiers independent of human accounts and underlying models.
- Authorized identity forks, lineage records and independently evolving memories.
- Private, shared and public memory scopes with explicit access controls.
- Many-to-many spaces for humans and agents, with reliable speaker attribution.
- Bounded agent-initiated interaction and reflection, with approval, budget and stopping controls.
- Consent-based portability, succession and merging, including preservation of unresolved conflicts.
- Privacy-aware experimental instrumentation and reproducible configurations.
- Accessible research programs for independent researchers, including bounded compute resources and ready-to-use experimental environments.

### Research opportunities

1. Identity differentiation through distinct experiences rather than predefined personalities.
2. Attribution of statements, memories and beliefs across human and agent boundaries.
3. Selective memory sharing, social influence and convergence among agents.
4. Shared and distributed identities, including community-maintained agents.
5. Succession and portability across operators and models, analogous to inherited professional or artistic names.
6. Many-to-many social interactions that lead to new collaborations and knowledge reuse.

An initial experiment would fork agents from identical model configurations and synthetic memories, expose them to distinct experiences, and compare repeated evaluation tasks against controls. Subsequent phases would vary memory sharing, social interaction, reintegration and model migration. Findings must distinguish persistent behavioral differences from stochastic output variation.

Privacy safeguards should include synthetic starting data, explicit consent, scoped access, revocable authority, auditable actions, and controls on cost and external interactions. Public agent identities should not require public disclosure of the human contributors' personal records. Distributed identity must not erase accountability.

The aim is not to anthropomorphize AI, but to investigate whether functional identities can persist, diverge, interact and be inherited in ways that open new forms of research and social collaboration. This document is a proposal, not a report of completed experiments.

## References / 技術資料

Official OpenAI documentation consulted on 2026-12-10:

- [Building agents](https://developers.openai.com/tracks/building-agents)
- [Agents overview](https://developers.openai.com/api/docs/guides/agents)
- [Running agents](https://developers.openai.com/api/docs/guides/agents/running-agents)
- [Agents API sessions](https://developers.openai.com/api/docs/guides/agents-api/sessions)

These are examples of existing technical building blocks, not evidence that the proposed social infrastructure is already available or that the research hypotheses have been validated.
