# 消息队列、Kafka与异步系统 · OpenSkill Galaxy

面向后端微服务数据工程和高并发系统学习者的消息队列异步解耦削峰填谷KafaRabbitMQTopicPartition消费组可靠投递幂等消费与项目实战训练。

[开始学习](https://openskill-galaxy.github.io/module-message-queue-kafka/) · [学习路线](https://openskill-galaxy.github.io/module-message-queue-kafka/?page=%2Froutes) · [题库练习](https://openskill-galaxy.github.io/module-message-queue-kafka/?page=%2Fquestions) · [案例训练](https://openskill-galaxy.github.io/module-message-queue-kafka/?page=%2Fcases) · [返回主站](https://openskill-galaxy.github.io/)

本模块当前公开 **3 门课、6 节讲义、24 道练习题、3 套试卷和 1 个案例**。打开课程页可进入本章练习。题库记录最近作答结果，并在到期时给出复习入口。案例可保留草稿、导出作品和收回他人评语。

## 本地开发

使用 Node.js 22。课程、讲义和题库位于 [public/data](public/data/)，编辑后先校验再构建。

```bash
npm ci
npm run dev
node scripts/validate-data.mjs
npm run build
npm run preview
```

`main` 分支更新后由 GitHub Actions 发布到 GitHub Pages。[模块维护说明](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/MODULE_WORKFLOW.md) · [发布核验](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/GITHUB_PAGES_DEPLOY_GUIDE.md)

[MIT 许可](https://opensource.org/license/mit)
