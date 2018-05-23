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
Shrine::Attacher.promote { |data| PromoteJob.perform_later(data) }
Shrine::Attacher.delete { |data| DeleteJob.perform_later(data) }
```
```rb
class PromoteJob < ActiveJob::Base
  def perform(data)
    Shrine::Attacher.promote(data)
  end
end
```
```rb
class DeleteJob < ActiveJob::Base
  def perform(data)
    Shrine::Attacher.delete(data)
  end
end
```

## Sidekiq

```rb
Shrine::Attacher.promote { |data| PromoteJob.perform_async(data) }
Shrine::Attacher.delete { |data| DeleteJob.perform_async(data) }
```
```rb
class PromoteJob
  include Sidekiq::Worker
  def perform(data)
    Shrine::Attacher.promote(data)
  end
end
```
```rb
class DeleteJob
  include Sidekiq::Worker
  def perform(data)
    Shrine::Attacher.delete(data)
  end
end
```

## DelayedJob

```rb
Shrine::Attacher.promote { |data| Delayed::Job.enqueue PromoteJob.new(data) }
Shrine::Attacher.delete { |data| Delayed::Job.enqueue DeleteJob.new(data) }
```
```rb
PromoteJob = Struct.new(:data) do
  def perform
    Shrine::Attacher.promote(data)
  end
end
```
```rb
DeleteJob = Struct.new(:data) do
  def perform
    Shrine::Attacher.delete(data)
  end
end
```

## Resque

```rb
Shrine::Attacher.promote { |data| Resque.enqueue(PromoteJob, data) }
Shrine::Attacher.delete { |data| Resque.enqueue(DeleteJob, data) }
```
```rb
class PromoteJob
  def self.perform(data)
    Shrine::Attacher.promote(data)
  end
end
```
```rb
class DeleteJob
  def self.perform(data)
    Shrine::Attacher.delete(data)
  end
end
```

## SuckerPunch

```rb
Shrine::Attacher.promote { |data| PromoteJob.perform_async(data) }
Shrine::Attacher.delete { |data| DeleteJob.perform_async(data) }
```
```rb
class PromoteJob
  include SuckerPunch::Job
  def perform(data)
    Shrine::Attacher.promote(data)
  end
end
```
```rb
class DeleteJob
  include SuckerPunch::Job
  def perform(data)
    Shrine::Attacher.delete(data)
  end
end
```

## QueueClassic

```rb
Shrine::Attacher.promote { |data| QC.enqueue("PromoteJob.perform", data) }
Shrine::Attacher.delete { |data| QC.enqueue("DeleteJob.perform", data) }
```
```rb
class PromoteJob
  def self.perform(data)
    Shrine::Attacher.promote(data)
  end
end
```
```rb
class DeleteJob
  def self.perform(data)
    Shrine::Attacher.delete(data)
  end
end
```

## RocketJob

```rb
Shrine::Attacher.promote { |data| PromoteJob.create!(data: data) }
Shrine::Attacher.delete { |data| DeleteJob.create!(data: data) }
```
```rb
class PromoteJob < RocketJob::Job
  key :data, Hash

  def perform
    Shrine::Attacher.promote(data)
  end
end
```
```rb
class DeleteJob < RocketJob::Job
  key :data, Hash

  def perform
    Shrine::Attacher.delete(data)
  end
end
```

## Que

```rb
Shrine::Attacher.promote { |data| PromoteJob.enqueue(data) }
Shrine::Attacher.delete { |data| DeleteJob.enqueue(data) }
```
```rb
class PromoteJob < Que::Job
  def run(data)
    Shrine::Attacher.promote(data)
  end
end
```
```rb
class DeleteJob < Que::Job
  def run(data)
    Shrine::Attacher.delete(data)
  end
end
```

## Qu

```rb
Shrine::Attacher.promote { |data| PromoteJob.create(data) }
Shrine::Attacher.delete { |data| DeleteJob.create(data) }
```
```rb
class PromoteJob < Qu::Job
  def initialize(data)
    @data = data
  end

  def perform
    Shrine::Attacher.promote(@data)
  end
end
```
```rb
class DeleteJob < Qu::Job
  def initialize(data)
    @data = data
  end

  def perform
    Shrine::Attacher.delete(@data)
  end
end
```