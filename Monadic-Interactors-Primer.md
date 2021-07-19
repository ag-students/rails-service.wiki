## Важные элементы интеракторной архитектуры

Для правильного отделения доменной (бизнес-) логики от
простого рельсового каркаса (то есть, чтобы не лепить доменную логику в контроллерах или моделях)
был придуман паттерн "интерактор": доменная логика выносится в специальный функциональный объект,
именованный под свою задачу и имеющий интерфейс в виде метода `call`. Из контроллеров такие объекты
вызываются как функции, а результат их выполнения (данные + состояние ok | failure) используется
для формирования ответа фронтенду.

Чтобы детерминировать поведение системы в зависимости от состояния интеракторного вычисления, мы
используем Dry-библиотеку `dry-monads`, точнее — определённый там тип `Result` и характерные операции
на этом типе. Несмотря на страшное название из [Теории категорий](https://github.com/hmemcpy/milewski-ctfp-pdf),
всё это колдовство можно представить как ещё один [DSL](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D0%BC%D0%B5%D1%82%D0%BD%D0%BE-%D0%BE%D1%80%D0%B8%D0%B5%D0%BD%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B9_%D1%8F%D0%B7%D1%8B%D0%BA)
— например, в нашем случае это язык для организации цепочек вычислений, кажде звено в которых зависит от успеха/неуспеха
предыдущего.

Ниже приведены примеры для копипаста и смостоятельного изучения элементов архитектуры рельсоприложения
на монадных интеракторах.

Доп. литература:
1. [dry-monads](https://dry-rb.org/gems/dry-monads/1.3/)
2. [dry-types](https://dry-rb.org/gems/dry-types/1.2/)
3. [dry-initializer](https://dry-rb.org/gems/dry-initializer/3.0/)

### DSL для работы с монадными интеракторами в контроллерах

```ruby
module InteractorsDsl
  RENDERABLE_ERRORS = [
    ActiveModel::Error
  ].freeze

  private

  ##
  # Applies interactor to the context resolving into
  # either interactor success value rendering or interactor failure handling.
  #
  # @param interactor: functional class returning Dry::Result
  # @param context: parameter value to apply the interactor to
  # @param status: optional return status for the reply renderer (defaults to :ok)
  # @param block: optional block to yield with the interactor's success value
  #
  # @example Calling with custom interactor success value handler
  #   interact_with(Instances::Destroy, params[:id]) { head :no_content }
  #
  # @example Calling with a custom http status
  #   interact_with(Instances::Create, instance_params, :created)
  #
  def interact_with(interactor, context, status = :ok)
    on_success = block_given? ? ->(value) { yield(value) } : on_success_lambda(status)
    on_error = ->(error) { handle_interactor_failure(error) }
    interactor.call(context).either(on_success, on_error)
  end

  def handle_interactor_failure(error)
    case error
    when *RENDERABLE_ERRORS
      render_error(messages: error.try(:messages) || error.message)
    else raise error
    end
  end

  def on_success_lambda(status)
    ->(value) { render_serialized(value, status: status) }
  end
end
```

### Образец консёрна JsonApiController

```ruby
module JsonAPIController
  extend ActiveSupport::Concern

  included do
    include ActionController::Cookies

    rescue_from ActiveRecord::RecordNotFound, with: :render_not_found
    rescue_from ActionController::RoutingError, with: :render_not_found
  end

  private

  def serializer_options
    {}
  end

  def render_serialized(data, meta: {}, status: :ok)
    render jsonapi: data,
           include: serializer_options.fetch(:include) { [] },
           fields: serializer_options.fetch(:fields) { {} },
           expose: serializer_options.fetch(:expose) { {} },
           status: status,
           meta: meta
  end

  def render_not_found
    render json: {
      errors: [
        {
          title: 'Not found',
          status: 404
        }
      ]
    }, status: :not_found
  end

  def render_error(messages:)
    render json: {
      errors: Array.wrap(messages)
    }, status: :unprocessable_entity
  end

  def render_unauthorized
    render json: {
      errors: [
        {
          title: 'Unauthorized',
          status: 401
        }
      ],
      loginUrl: jwt_init_url,
      logoutUrl: jwt_logout_url
    }, status: :unauthorized
  end
end
```

### Пример экшена для JSON:API

```ruby
module API
  module V1
    class InstancesController < ::API::ApplicationController
      include InteractorsDsl

      deserializable_resource :instance, only: %i[create update]

      def index
        render_serialized Instance.all
      end

      def create
        interact_with(Instances::Create, instance_params, :created)
      end

      def show
        interact_with(Instances::Read, params[:id])
      end

      def update
        interact_with(
          Instances::Update,
          instance_params.merge(id: params[:id])
        )
      end

      def destroy
        interact_with(Instances::Destroy, params[:id]) { head :no_content }
      end

      private

      def instance_params
        params.require(:instance).permit(:name, :p1, :p2)
      end

      def serializer_options
        { include: [:entities] }
      end
    end
  end
end
```

### Пример интерактора, работающего с моделью

```ruby
module Instances
  class Create
    extend Dry::Initializer
    include Dry::Monads[:try, :result, :do]

    param :attrs

    def call
      model = yield build
      yield set_attributes(model, attrs)
      yield validate(model)
      yield save(model) if model.changed?
      Success(model)
    end

    class << self
      def call(*args, &block)
        new(*args).call(&block)
      end

      def new(*args)
        args << args.pop.symbolize_keys if args.last.is_a?(Hash)
        super(*args)
      end
    end

    private

    def model_class
      Instance
    end

    def build
      Success(model_class.new)
    end

    def set_attributes(model, attrs)
      model.attributes = attrs
      Success(model)
    end

    def validate(model)
      model.valid? ? Success(model) : Failure(model.errors)
    end

    def save(model)
      Try { model.tap(&:save) }.to_result
    end
  end
end
```

### Пример серверного интерактора с фильтрами

```ruby
class Index < BaseInteractor
  Dry::Validation.load_extensions(:monads)

  param :filter_params, proc(&:to_h), optional: true

  FilterSchema = Dry::Validation.Params do
    optional(:user_id).filled(:int?)
    optional(:since).filled(:date?)
    optional(:through).filled(:date?)

    rule(since: %i[since through]) do |since, through|
      through.filled?.then since.filled?
    end

    rule(through: %i[since through]) do |since, through|
      since.filled?.then through.filled?
    end

    rule(through: %i[since through]) do |since, through|
      (since.filled? & through.filled?) > since.lteq?(value(:through))
    end
  end

  def call
    filters = yield accept_filter_params
    apply_filters(initial_scope, filters)
  end

  private

  def initial_scope
    @initial_scope ||= Slot
                       .filled_slots
                       .not_vacations
                       .includes(:project)
  end

  def accept_filter_params
    FilterSchema
      .call(filter_params)
      .to_monad
  end

  def apply_filters(scope, filters)
    Try {
      scope = apply_filter(
        scope, filters, if: -> { filters[:user_id].blank? }
      ) { |s, fs| s.where(fs.slice(:user_id)) }
      scope = apply_filter(
        scope, filters, if: -> { filters[:since].blank? }
      ) { |s, fs| s.current_at(*fs.values_at(:since, :through)) }
      scope
    }.to_result
  end

  def apply_filter(scope, filters, opts = { if: -> { false } })
    return scope if opts[:if].call

    yield(scope, filters)
  end
end
```

### Пример метода запроса данных из сервера

```ruby
def connection
  @connection ||= Faraday.new(
    api_host,
    headers: { Authorization: "Bearer #{auth_token}" },
    ssl:     { verify: false }
  )
end
```

```ruby
connection.get('resources', { filter: { since: ..., through: ..., user_id: ... } }) {|request| ... } ⇒ Faraday::Response
```
