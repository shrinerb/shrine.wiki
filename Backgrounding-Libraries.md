Shrine requires you to define and call background jobs directly, which means you can integrate Shrine with any backgrounding library:

* [ActiveJob](#activejob)
* [Sidekiq](#sidekiq)
* [DelayedJob](#delayedjob)
* [Resque](#resque)
* [SuckerPunch](#suckerpunch)
* [QueueClassic](#queueclassic)
* [RocketJob](#rocketjob)
* [Que](#que)
* [Qu](#qu)
* ...

First you need to load the plugin:

```rb
Shrine.plugin :backgrounding
```

## ActiveJob

```rb
Shrine::Attacher.promote_block { PromoteJob.perform_later(record, name, file_data) }
Shrine::Attacher.destroy_block { DestroyJob.perform_later(self.class, data) }
```
```rb
class PromoteJob < ActiveJob::Base
  def perform(record, name, file_data)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob < ActiveJob::Base
  def perform(attacher_class, data)
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```

## Sidekiq

```rb
Shrine::Attacher.promote_block { PromoteJob.perform_async(record.class, record.id, name, file_data) }
Shrine::Attacher.destroy_block { DestroyJob.perform_async(self.class, data) }
```
```rb
class PromoteJob
  include Sidekiq::Worker

  def perform(record_class, record_id, name, file_data)
    record   = Object.const_get(record_class).find(record_id)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob
  include Sidekiq::Worker

  def perform(attacher_class, data)
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```

## Resque

```rb
Shrine::Attacher.promote_block { Resque.enqueue(PromoteJob, record.class, record.id, name, file_data) }
Shrine::Attacher.destroy_block { Resque.enqueue(DestroyJob, self.class, data) }
```
```rb
class PromoteJob
  def self.perform(record_class, record_id, name, file_data)
    record   = Object.const_get(record_class).find(record_id)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob
  def self.perform(attacher_class, data)
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```

## SuckerPunch

```rb
Shrine::Attacher.promote_block { PromoteJob.perform_async(record.class, record.id, name, file_data) }
Shrine::Attacher.destroy_block { DestroyJob.perform_async(self.class, data) }
```
```rb
class PromoteJob
  include SuckerPunch::Job

  def perform(record_class, record_id, name, file_data)
    record   = Object.const_get(record_class).find(record_id)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob
  include SuckerPunch::Job

  def perform(attacher_class, data)
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```

## QueueClassic

```rb
Shrine::Attacher.promote_block { QC.enqueue("PromoteJob.perform", record.class, record.id, name, file_data) }
Shrine::Attacher.destroy_block { QC.enqueue("DestroyJob.perform", self.class, data) }
```
```rb
class PromoteJob
  def self.perform(record_class, record_id, name, file_data)
    record   = Object.const_get(record_class).find(record_id)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob
  def self.perform(attacher_class, data)
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```

## RocketJob

```rb
Shrine::Attacher.promote_block { PromoteJob.create!(record_class: record.class, record_id: record.id, name: name, file_data: file_data) }
Shrine::Attacher.destroy_block { DestroyJob.create!(attacher_class: self.class, data: data) }
```
```rb
class PromoteJob < RocketJob::Job
  field :record_class, type: String
  field :record_id,    type: String
  field :name,         type: String
  filed :file_data,    type: Hash

  def perform
    record   = Object.const_get(record_class).find(record_id)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob < RocketJob::Job
  field :attacher_class, type: String
  field :data,           type: Hash

  def perform
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```

## Que

```rb
Shrine::Attacher.promote_block { PromoteJob.enqueue(record.class, record.id, name, file_data) }
Shrine::Attacher.destroy_block { DestroyJob.enqueue(self.class, data) }
```
```rb
class PromoteJob < Que::Job
  def run(record_class, record_id, name, file_data)
    record   = Object.const_get(record_class).find(record_id)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob < Que::Job
  def run(attacher_class, data)
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```

## Qu

```rb
Shrine::Attacher.promote_block { PromoteJob.create(record.class, record.id, name, file_data) }
Shrine::Attacher.destroy_block { DestroyJob.create(self.class, data) }
```
```rb
class PromoteJob < Qu::Job
  extend Dry::Initializer

  param :record_class
  param :record_id
  param :name
  param :file_data

  def perform
    record   = Object.const_get(record_class).find(record_id)
    attacher = Shrine::Attacher.retrieve(model: record, name: name, file: file_data)
    attacher.atomic_promote
  end
end
```
```rb
class DestroyJob < Qu::Job
  extend Dry::Initializer

  param :attacher_class
  param :data

  def perform
    attacher = Object.const_get(attacher_class).from_data(data)
    attacher.destroy
  end
end
```
