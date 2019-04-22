## SQS API:
 - [ ] AddPermission
 - [ ] ChangeMessageVisibility
 - [ ] ChangeMessageVisibilityBatch
 - [x] CreateQueue
   - [x] \(Required) QueueName
   - Attributes
     - [ ] DelaySeconds
     - [ ] MaximumMessageSize
     - [ ] MessageRetentionPeriod
     - [ ] Policy
     - [ ] ReceiveMessageWaitTimeSeconds
     - [ ] RedrivePolicy
     - [ ] VisibilityTimeout
     - [ ] KmsMasterKeyId
     - [ ] KmsDataKeyReusePeriodSeconds
     - [ ] FifoQueue
     - [ ] ContentBasedDeduplication
 - [x] DeleteMessage
 - - [x] \(Optional) QueueNamePrefix
 - [ ] DeleteMessageBatch
 - [x] DeleteQueue
 - - [x] \(Required) QueueUrl
 - [ ] GetQueueAttributes
 - [ ] GetQueueUrl
 - [ ] ListDeadLetterSourceQueues
 - [ ] ListQueues **************
 - [ ] ListQueueTags
 - [ ] PurgeQueue
 - [ ] ReceiveMessage
 - [ ] RemovePermission
 - [ ] SendMessage
 - [ ] SendMessageBatch
 - [ ] SetQueueAttributes
 - [ ] TagQueue
 - [ ] UntagQueue


## Supported Queue Attributes

 - [x] VisibilityTimeout
 - [x] ReceiveMessageWaitTimeSeconds
 - [x] RedrivePolicy