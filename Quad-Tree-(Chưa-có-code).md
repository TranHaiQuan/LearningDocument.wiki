## Mục đích sử dụng:
- Chia nhỏ vùng không gian dựa vào vertex data
- Có thẻ dùng để random cây, enemy trong 1 map để không bị trùng nhau quá nhiều mà dàn trải cả map.


quad tree là cấu trúc dữ liệu dạng cây được định danh trong không trong đó mỗi node sẽ chia làm 4 node con

=> Nó sẽ có thể là vô cùng nếu cứ mỗi node đều chưa 4 node con, và mỗi node con lại chứa 4 node con -> vô cùng
-> Nên phải kiểm soát được vấn đề này -> lỗi thấy mẹ

### ## Cấu trúc:
### Fields:
	bounds: bao quanh của quad. MỖi điểm sẽ kiểm tra xem điểm đó có nằm trong quad này hay không
	children:  Nếu số lượng con bị tràn thì sẽ chia phần đó làm 4 phần con nữa 
	maxPoints: Số lượng data max mà node có thể giữ. nếu vượt quá. quad sẽ được chia nhỏ
	points: data thực tế hoặc chỉ là bộ đếm đếm kiểm tra các maxpoint chéo nhau
### Methods:
	CreateQuad
	Insert
	Quad
	Subdivide