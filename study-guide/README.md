# Tổng hợp khóa Refactoring SQL for Modularity (VS Code)

Khóa học của dbt Labs dạy cách biến một câu SQL cũ, dài và rối thành các model dbt nhỏ, dễ đọc, dễ bảo trì, rồi chứng minh kết quả không đổi bằng audit. Thời lượng khoảng 4 giờ: khoảng 90 phút video và 2,5 giờ thực hành. File này tổng hợp lý thuyết và toàn bộ bài thực hành của phần Learn the refactoring process, viết lại từ ghi chú học tập trên Google Docs.

Bài thực hành nằm ngay trong repo này, dùng lại dữ liệu Snowflake (raw.jaffle_shop, raw.stripe) và profile jaffle_shop của khóa dbt Fundamentals.

## Quy trình refactor 6 bước

1. Di chuyển code cũ vào dbt nguyên trạng (migrate 1:1) và cho nó chạy được.
2. Khai báo source, thay mọi tên bảng viết cứng bằng {{ source() }}.
3. Chọn chiến lược refactor: song song với bản cũ hoặc trên một branch mới.
4. Gom nhóm CTE và dọn dẹp hình thức: import CTE, logical CTE, final CTE, select * from final.
5. Tập trung phép biến đổi và tách model: staging, intermediate, model cuối.
6. Audit: so bản cũ với bản mới và giải thích mọi chỗ lệch.

## Kiến thức lý thuyết

- Refactor là viết lại code cho gọn, rõ và dễ bảo trì mà kết quả không đổi. Nguyên tắc số một: luôn giữ một bản gốc để so sánh, vì không có bản gốc thì không chứng minh được kết quả không đổi.
- Hai chiến lược: refactor song song (bản gốc nằm ở models/legacy, bản sửa ở models/marts; hợp khi code chưa lên production) và refactor trên branch mới (bản gốc là bản trên main; hợp khi code đã chạy production). Xong việc thì xóa bản legacy.
- Source khai báo nơi chứa dữ liệu thô một lần trong YAML; đổi vị trí dữ liệu chỉ sửa một dòng, lineage có node nguồn, và test được trên nguồn.
- Dọn dẹp hình thức không đổi logic: chữ thường (quy ước của dbt), mỗi mệnh đề một dòng, dòng không quá 80 ký tự, tách case when dài, dùng nút Format hoặc SQLFluff.
- Mỗi model theo bố cục 5 phần: with, import CTE (mỗi nguồn một CTE select *), logical CTE (mỗi CTE một việc), final CTE, select * from final. Import CTE đặt đầu file như danh sách nguyên liệu; subquery tách thành CTE để đọc từ trên xuống.
- Staging chỉ chứa biến đổi 1:1 trên đúng một bảng: đổi tên cột (id → order_id, status → order_status), đổi đơn vị (cent → đô la), nối họ tên, liệt kê rõ từng cột. Hai câu hỏi để đưa một phép biến đổi xuống staging: làm được chỉ với một bảng không, và giá trị có phải sinh ra do join không. Cả hai là Có thì đưa xuống.
- Grain là câu trả lời cho câu hỏi mỗi dòng đại diện cho cái gì. Mỗi CTE và mỗi model chỉ nên có một grain: int_orders ở cấp đơn hàng, int_customers ở cấp khách hàng.
- Fan-out (bung dòng): join A với B mà một dòng A khớp nhiều dòng B thì số dòng tăng, đếm và cộng sẽ sai. Cách tránh: tổng hợp trước (gộp payments theo order_id), join sau.
- Lọc càng sớm càng tốt và chỉ lọc một lần. Kiểm tra bằng select distinct trước khi group by theo một cột hoặc trước khi xóa một bộ lọc; bộ lọc không lọc được gì là code chết.
- Intermediate model (tiền tố int_) là bán thành phẩm giữa staging và mart: tách ra khi một nhóm CTE có grain riêng, logic dài, hoặc model khác có thể dùng lại. Logic ngắn chỉ dùng một chỗ thì giữ là CTE.
- Window function tính trên một nhóm dòng nhưng không gộp dòng, khác group by. Thay self-join tính tổng cộng dồn bằng sum() over (partition by ... order by ...), và lấy ngày đơn đầu tiên bằng first_value() over hoặc min() over. Luôn thêm tiêu chí phụ trong order by (order_date, order_id) để thứ tự cố định.
- Đặt tên rõ nghĩa, kể cả khi tên dài (customer_total_lifetime_value). Để không làm hỏng dashboard và để audit so được cột với cột, final CTE đổi tên cột về như bản cũ.
- Chia an toàn: x / nullif(y, 0) trả về null thay vì lỗi chia cho 0; Snowflake có thêm div0. Phần UDF cuối khóa đóng gói phép chia an toàn thành hàm dùng lại.
- SQL thuần dễ đọc với mọi người; Jinja giảm lặp nhưng khó đọc hơn. Chỉ dùng Jinja khi thật sự cần.
- Audit bằng package audit_helper: compare_row_counts so số dòng (nhanh, đọc metadata), compare_all_columns ghép theo khóa chính và so từng cột. Macro đọc dữ liệu thật phải nằm trong {% if execute %}: dbt chỉ chạy chúng ở giai đoạn execute, không chạy lúc parse project.
- Đọc kết quả audit theo thứ tự: số dòng, cột nào lệch, dòng nào lệch, vì sao lệch. Lệch mong đợi (như sửa fan-out: bản cũ 113 dòng, bản mới 99 dòng) phải được chứng minh, ví dụ các dòng lẻ ở bản cũ cộng lại bằng dòng gộp ở bản mới (5 + 14 = 19).

## Các bước thực hành

Mỗi bước làm trên một branch riêng của repo, tên ghi ở đầu bước. Sau mỗi bước chạy model và so nhanh với bản legacy trước khi đi tiếp.

### Bước 1 · Di chuyển code cũ (branch step-1-migrate-legacy)

1. Tạo thư mục models/legacy và file customer_orders_legacy.sql, dán câu truy vấn cũ của khóa học. Chỉ giữ câu select: bỏ create or replace view và phần metadata, vì dbt tự sinh lệnh DDL.
2. Chạy dbtf run -s customer_orders_legacy. Snowflake có view customer_orders_legacy trong schema phát triển.
3. Tạo thư mục models/marts và file fct_customer_orders.sql, dán đúng câu truy vấn đó. Đây là bản sẽ refactor; bản legacy giữ nguyên để audit (Bước 3: refactor song song).
4. Chạy dbtf run -s fct_customer_orders.

### Bước 2 · Khai báo source (branch step-2-sources)

1. Tạo models/staging/jaffle_shop và models/staging/stripe.
2. Tạo _src_jaffle_shop.yml (bảng customers, orders) và _src_stripe.yml (bảng payment). Kiểm tra schema của stripe là stripe, không phải jaffle_shop:

```yaml
sources:
  - name: jaffle_shop
    database: raw
    schema: jaffle_shop
    tables:
      - name: customers
      - name: orders

sources:
  - name: stripe
    database: raw
    schema: stripe
    tables:
      - name: payment
```

3. Đếm các chỗ viết cứng (tìm chữ raw.): có 6 chỗ. Thay từng chỗ bằng {{ source('jaffle_shop', 'orders') }}, {{ source('stripe', 'payment') }}..., rồi chạy lại fct_customer_orders. Lineage có 3 node source.

### Bước 3 · Chọn chiến lược refactor

1. Chọn refactor song song: bản legacy ở models/legacy không sửa nữa, mọi thay đổi làm trên models/marts/fct_customer_orders.sql. Bước này không có code mới; ghi lựa chọn vào ghi chú của Bước 1.

### Bước 4 · Gom nhóm CTE và dọn dẹp hình thức (branch step-4-cte-groupings)

1. Dọn hình thức: Toggle Word Wrap, Transform to Lowercase, mỗi mệnh đề một dòng, tách case when, dòng không quá 80 ký tự (hoặc bấm Format).
2. Thêm with và ba import CTE customers, orders, payments (select * from source); các lệnh from phía sau tham chiếu tên CTE.
3. Chuyển mọi subquery thành CTE (ví dụ completed_payments, paid_orders), bọc câu select cuối vào CTE final và thêm select * from final.
4. Thay self-join tính customer_lifetime_value bằng window function, thêm chú thích cho mỗi window function và case when:

```sql
sum(paid_orders.total_amount_paid) over (
    partition by paid_orders.customer_id
    order by paid_orders.order_date, paid_orders.order_id
) as customer_lifetime_value
```

5. Ghi tên bảng trước tên cột, bỏ alias một chữ cái (a, b, c, p, x).
6. Thay CTE customer_orders (min(order_date)) bằng first_value() over, bỏ join tới nó, viết lại cột nvsr và fdos. Chạy lại và so số dòng với legacy.

### Bước 5a · Tách staging model (branch step-5a-staging)

1. Trong fct_customer_orders, gắn nhãn -- staging cho các CTE không join và -- marts cho các CTE có join; xóa CTE làm trùng việc (ví dụ CTE b lặp lại CTE customers) và sửa mọi tham chiếu.
2. Chuyển các biến đổi 1:1 lên CTE staging: đổi tên cột, round(amount / 100.0, 2) as payment_amount, nối họ tên, valid_order_date. Lấy đủ danh sách cột từ information_schema hoặc Preview CTE.
3. Tạo stg_jaffle_shop__customers.sql, stg_jaffle_shop__orders.sql, stg_stripe__payment.sql theo khuôn source → transformed → select. Ví dụ cho orders:

```sql
with

source as (
    select * from {{ source('jaffle_shop', 'orders') }}
),

transformed as (
    select
        id as order_id,
        user_id as customer_id,
        order_date,
        status as order_status,
        case
            when status not in ('returned', 'return_pending')
            then order_date
        end as valid_order_date
    from source
)

select * from transformed
```

4. Xóa các CTE staging khỏi fct_customer_orders, đổi import CTE sang {{ ref('stg_...') }} và sửa tên cột (customer_id thay cho id...).
5. Chạy dbtf run -s +fct_customer_orders: 3 staging model build trước, rồi tới model fact.

### Bước 5b · Sắp xếp marts và tách int_orders (branch step-5b-intermediate)

1. Đưa bộ lọc payment_status `<>` 'fail' lên import CTE payments. Kiểm tra bộ lọc order_status bằng select distinct; không lọc được gì thì xóa.
2. Tạo CTE order_totals (gộp thanh toán theo order_id) và CTE order_values_joined (left join vào orders); bỏ join tới payments ở các CTE phía sau.
3. Thay các câu case when về trạng thái đơn bằng cột valid_order_date từ staging; chỗ chỉ cần kiểm tra thì dùng valid_order_date is not null.
4. Tạo models/marts/intermediate/int_orders.sql chứa phần cấp đơn hàng, rồi cho fct_customer_orders import {{ ref('int_orders') }}:

```sql
with

orders as (
    select * from {{ ref('stg_jaffle_shop__orders') }}
),

payments as (
    select * from {{ ref('stg_stripe__payment') }}
    where payment_status != 'fail'
),

order_totals as (
    select
        order_id,
        max(payment_created) as payment_finalized_date,
        sum(payment_amount) as total_amount_paid
    from payments
    group by 1
),

paid_orders as (
    select
        orders.*,
        order_totals.total_amount_paid,
        order_totals.payment_finalized_date
    from orders
    left join order_totals
        on orders.order_id = order_totals.order_id
)

select * from paid_orders
```

5. Ghi rõ order by order_date, order_id trong mọi window function, xóa các chú thích tạm, chạy dbtf run -s +fct_customer_orders.

### Bước 5c · Hoàn thiện model cuối (branch step-5c-final-model)

1. Tạo CTE customer_orders: orders inner join customers, lấy orders.* và thông tin khách hàng.
2. Chuyển các phép tổng hợp cấp khách hàng thành window function partition by customer_id: count(*) as order_count, sum(nvl2(valid_order_date, 1, 0)) as non_returned_order_count, sum(nvl2(valid_order_date, order_value_dollars, 0)) as total_lifetime_value, array_agg(order_id) as order_ids.
3. Tạo CTE add_avg_order_values tính total_lifetime_value / nullif(non_returned_order_count, 0) as avg_non_returned_order_value.
4. Xóa CTE customer_order_history; tách phần cấp khách hàng sang models/marts/intermediate/int_customers.sql và import nó vào fct_customer_orders.
5. Giữ final CTE: rà từng cột, đặt lại đúng tên cột cuối của bản legacy để audit. Chạy dbtf run -s +fct_customer_orders.

### Bước 6 · Audit (branch step-6-audit)

1. Tạo packages.yml ở thư mục gốc với package dbt-labs/audit_helper (khóa học dùng 0.12.2; xem bản mới nhất trên hub.getdbt.com), rồi chạy dbtf deps.
2. Tạo file nháp models/_scratch_audit.sql (Preview không chạy được ngoài thư mục models), dán đoạn so số dòng rồi Preview (Ctrl+Enter). Xong thì xóa file nháp, không commit; truy vấn cần giữ làm bằng chứng thì lưu vào thư mục analyses:

```jinja
{% if execute %}
{% set old_relation = ref('customer_orders_legacy') %}
{% set dbt_relation = ref('fct_customer_orders') %}

{{ audit_helper.compare_row_counts(
    a_relation = old_relation,
    b_relation = dbt_relation
) }}
{% endif %}
```

3. So từng cột theo khóa chính order_id:

```jinja
{% if execute %}
{{ audit_helper.compare_all_columns(
    a_relation = ref('customer_orders_legacy'),
    b_relation = ref('fct_customer_orders'),
    primary_key = 'order_id'
) }}
{% endif %}
```

4. Đọc kết quả: cột nào không perfect match. Mở SQL đã biên dịch, bỏ phần tổng kết, lọc theo tên cột viết hoa (ví dụ TOTAL_AMOUNT_PAID) và perfect_match = false để xem từng dòng lệch.
5. Viết truy vấn đối chiếu bằng full outer join, kiểm chứng các dòng lẻ ở bản cũ cộng lại bằng dòng gộp ở bản mới:

```sql
with

legacy as (
    select order_id, total_amount_paid
    from {{ ref('customer_orders_legacy') }}
),

refactored as (
    select order_id, total_amount_paid
    from {{ ref('fct_customer_orders') }}
)

select
    coalesce(legacy.order_id, refactored.order_id) as order_id,
    coalesce(legacy.total_amount_paid, refactored.total_amount_paid) as total_amount_paid,
    legacy.order_id is not null as in_legacy,
    refactored.order_id is not null as in_refactored
from legacy
full outer join refactored
    on legacy.order_id = refactored.order_id
    and legacy.total_amount_paid = refactored.total_amount_paid
where (legacy.order_id is not null) != (refactored.order_id is not null)
order by order_id
```

6. Ghi kết luận audit vào ghi chú (lệch ở đâu, vì sao, vì sao chấp nhận), lưu kết quả CSV, rồi xóa bản legacy khi đã chắc chắn.

## Cấu trúc project sau khi refactor

```text
models/
├── legacy/
│   └── customer_orders_legacy.sql      bản gốc, giữ nguyên để audit
├── staging/
│   ├── jaffle_shop/
│   │   ├── _src_jaffle_shop.yml
│   │   ├── stg_jaffle_shop__customers.sql
│   │   └── stg_jaffle_shop__orders.sql
│   └── stripe/
│       ├── _src_stripe.yml
│       └── stg_stripe__payment.sql
└── marts/
    ├── intermediate/
    │   ├── int_orders.sql              cấp đơn hàng
    │   └── int_customers.sql           cấp khách hàng
    └── fct_customer_orders.sql         model cuối
packages.yml                            audit_helper
```

Lineage: 3 source → 3 staging model → int_orders và int_customers → fct_customer_orders.

## Lưu ý quan trọng

- Copy file source của jaffle_shop sang stripe dễ quên sửa schema; ghi chú gốc của khóa cũng mắc lỗi này.
- Giá trị trạng thái thật trong dữ liệu là return_pending, không phải pending; luôn kiểm tra bằng select distinct status trước khi viết điều kiện.
- Khi đổi tên cột ở staging, mọi chỗ phía sau dùng tên cũ sẽ lỗi; sửa từng chỗ, không Replace All mù quáng (dễ đổi nhầm chữ a trong từ khác).
- Lỗi ambiguous column khi hai bảng trong join có cột trùng tên (customer_id): ghi tên bảng trước tên cột.
- Phép chia có thể chia cho 0 nhưng model vẫn chạy nếu cột đó chưa được dùng; luôn dùng nullif hoặc div0.
- nvl2 không có trên BigQuery; cách viết dùng được mọi nơi là sum(case when valid_order_date is not null then 1 else 0 end).
- Trong Snowflake, tên cột lưu bằng chữ hoa, nên lọc kết quả audit_helper theo column_name phải viết hoa.
- Trong bài thực hành, cột tiền là total_amount_paid; video dùng một model khác nên tên là order_value_dollars.
- Phần UDF (intro to UDFs, Creating a UDF, Importing a UDF) trong ghi chú Google Docs hiện chỉ có ảnh chụp, chưa có ghi chú chữ nên chưa đưa vào tổng hợp.
