<template>
    <div class="row">
        <div class="col-lg-12">
            <div class="card radius-10 border-top border-0 border-3 border-info">
                <div class="card-header d-flex justify-content-between">
                    <h4 class="mt-2"><b>DANH SACH PHIM</b></h4>
                    <button class="btn btn-primary"  data-bs-toggle="modal" data-bs-target="#exampleModal" >
                        Them phim
                    </button>
                </div>
                <div class="card-body table-responsive">
                    <div class="input-group mb-3">
                        <input type="text" class="form-control" placeholder="Tìm kiếm khách hàng...">
                        <button class="btn btn-success input-group-text" style="width: 155px;">Tìm
                            kiếm</button>
                    </div>

                    <table class="table table-bordered table-hover  ">
                        <thead>
                            <tr class="bg-primary text-light text-nowrap">
                                <th class="text-center">#</th>
                                <th class="text-center">Ten phim</th>
                                <th class="text-center">Hinh ảnh</th>
                                <th class="text-center">Đạo diễn</th>
                                <th class="text-center">Ngày phát hành</th>
                                <th class="text-center">Quốc gia</th>
                                <th class="text-center">Trạng thái</th>
                                <th class="text-center">Action</th>
                            </tr>
                        </thead>

                        <tbody>
                            <template v-for="(value, index) in list_phim" :key="index">
                                <tr>
                                    <td class="text-center">{{ index + 1 }}</td>
                                    <td class="align-middle">{{ value.ten_phim }}</td>
                                    <td class="align-middle"><img v-bind:src="value.hinh_anh" style="height: 90px;">
                                    </td>
                                    <td class="align-middle">{{ value.dien_vien }}</td>
                                    <td class="align-middle">{{ value.ngay_phat_hanh }}</td>
                                    <td class="align-middle">{{ value.quoc_gia }}</td>
                                    <td class="align-middle">
                                        <button class="btn btn-primary" style="width: 100%;">{{ value.tinh_trang
                                            }}</button>
                                    </td>
                                    <td class="align-middle" style="width: 180px;">
                                        <button class="btn btn-info me-3" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Chi tiết</button>
                                        <button class="btn btn-info me-3" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Cấp nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
                            </template>
                        </tbody>
                    </table>

                </div>
            </div>
        </div>
    </div>
    <!-- Modal them moi -->
    <div class="modal fade" id="exampleModal" tabindex="-1" aria-hidden="true">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Thêm mới phim</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Tên phim</label>
                            <input type="text" class="form-control" placeholder="Nhập tên phim" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Hình ảnh</label>
                            <input type="email" class="form-control" placeholder="Nhập URL hình ảnh" />
                        </div>
                        <div class="col-md-3 mb-3">
                            <label class="form-label">Đạo diễn</label>
                            <input type="password" class="form-control" placeholder="Nhập tên đạo diễn" />
                        </div>
                        <div class="col-md-5 mb-3">
                            <label class="form-label">Diễn viên</label>
                            <input type="password" class="form-control" placeholder="Nhập tên diễn viên" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Nha xuất bản</label>
                            <input type="phone" class="form-control" placeholder="Nhập nhà xuất bản" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Quốc gia</label>
                            <input type="text" class="form-control" placeholder="Nhập quốc gia" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Ngôn ngữ</label>
                            <input type="text" class="form-control" placeholder="Nhập ngôn ngữ" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Ngày phát hành</label>
                            <input type="Date" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Thể loại</label>
                            <input type="text" class="form-control" placeholder="Nhap thể loại" />
                        </div>
                        <div class="col-md-3 mb-3">
                            <label class="form-label">Thời lượng</label>
                            <input type="text" class="form-control" placeholder="Phút" />
                        </div>
                        <div class="col-md-3 mb-3">
                            <label class="form-label">Trạng thái</label>
                            <select class="form-control ">
                                <option><b>Chọn trạng thái</b></option>
                                <option>không hoạt động</option>
                            </select>
                        </div>
                        <div class="col-md-12 mb-3">
                            <label class="form-label">Mô tả</label>
                            <textarea class="form-control" cols="7" rows="7">Nhập mô tả phim</textarea>
                        </div>
                        <div class="col-md-12 mb-3">
                            <label class="form-label">Trailer</label>
                            <input type="text" class="form-control" placeholder="Nhập URL trailer" />
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>
                    <button type="button" class="btn btn-primary" data-bs-dismiss="modal">
                        Thêm mới
                    </button>
                </div>
            </div>
        </div>
    </div>
    <!-- Modal chi tiết -->
    <div class="modal fade" id="updateModal" tabindex="-1" aria-hidden="true">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Chi tiết phim</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-lg-12">
                            <img style="height: 180px;" class="text-center w-100"
                                src="https://tse3.mm.bing.net/th/id/OIP.plFZOwid3hzX7XAwtsd8PAHaEA?pid=Api&P=0&h=180 ">
                        </div>
                        <div class="row mt-3">
                            <div class="col-lg-4">
                                <img style="height: 270px;" class="w-100"
                                    src="https://static.vieon.vn/vieplay-image/poster_v4/2021/03/16/vn81czmp_660x946-joker.jpg">
                            </div>
                            <div class="col-lg-8">
                                <table class="table table-bordered table-hover">
                                    <thead>
                                        <tr>
                                            <th><b>Ten phim</b></th>
                                            <th>The dark knight</th>
                                        </tr>
                                        <tr>
                                            <th><b>Dao dien</b></th>
                                            <th>Christoper Nolan</th>
                                        </tr>
                                        <tr>
                                            <th><b>Dien vien</b></th>
                                            <th>Christoper Nolan</th>
                                        </tr>
                                        <tr>
                                            <th><b>Nha xuat ban</b></th>
                                            <th>Christoper Nolan</th>
                                        </tr>
                                        <tr>
                                            <th><b>Ngay phat hanh</b></th>
                                            <th>Christoper Nolan</th>
                                        </tr>
                                        <tr>
                                            <th><b>The loai</b></th>
                                            <th>Christoper Nolan</th>
                                        </tr>
                                        <tr>
                                            <th><b>Ngon ngu</b></th>
                                            <th>Christoper Nolan</th>
                                        </tr>
                                        <tr>
                                            <th><b>Thoi luong</b></th>
                                            <th>Christoper Nolan</th>
                                        </tr>
                                    </thead>
                                </table>
                            </div>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-lg-12">
                            <div class="card-header">
                                <h3>Nội Dung Phim</h3>
                                <p>Khi mối đe dọa gọi là jocker xuất hiện từ quá khứ bí ẩn của mình , tàn phá và gây hỗn
                                    loại, hiệp sĩ bóng đêm phải châp nhận một trong những thưe thách tâm lý</p>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>
                </div>
            </div>
        </div>
    </div>
     <!-- Modal cập nhật-->
    <div class="modal fade" id="deleteModal" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h1 class="modal-title fs-5" id="exampleModalLabel"><b>Cập nhật thông tin phim</b></h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
               <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Tên phim</label>
                            <input type="text" class="form-control" value="sát thủ " />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Hình ảnh</label>
                            <input type="email" class="form-control"
                                value="https://cdn.galaxycine.vn/media/2025/6/20/mot-nua-hoan-hao-500_1750391504780.jpg" />
                        </div>
                        <div class="col-md-3 mb-3">
                            <label class="form-label">Đạo diễn</label>
                            <input type="text" class="form-control" value="thành" />
                        </div>
                        <div class="col-md-5 mb-3">
                            <label class="form-label">Diễn viên</label>
                            <input type="text" class="form-control" value="Thành" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Nha xuất bản</label>
                            <input type="text" class="form-control" value="Đỗ Thiên Thành" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Quốc gia</label>
                            <input type="text" class="form-control" value="Việt Nam" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Ngôn ngữ</label>
                            <input type="text" class="form-control" value="english" />
                        </div>
                        <div class="col-md-4 mb-3">
                            <label class="form-label">Ngày phát hành</label>
                            <input type="Date" class="form-control" value="1-2-2025" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Thể loại</label>
                            <input type="text" class="form-control" value="hành động" />
                        </div>
                        <div class="col-md-3 mb-3">
                            <label class="form-label">Thời lượng</label>
                            <input type="text" class="form-control" value="2h" />
                        </div>
                        <div class="col-md-3 mb-3">
                            <label class="form-label">Trạng thái</label>
                            <select class="form-control ">
                                <option><b>Chọn trạng thái</b></option>
                                <option>Đang chiếu</option>
                                <option>Chưa chiếu</option>
                            </select>
                        </div>
                        <div class="col-md-12 mb-3">
                            <label class="form-label">Mô tả</label>
                            <textarea class="form-control" cols="7" rows="7">ôi cuộc đời là nhưngc niềm đau</textarea>
                        </div>
                        <div class="col-md-12 mb-3">
                            <label class="form-label">Trailer</label>
                            <input type="text" class="form-control"
                                value="https://www.youtube.com/results?search_query=phim+h%C3%A0nh+%C4%91%E1%BB%99ng" />
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    

</template>
<script>
import axios from 'axios';

export default {
    data() {
        return {
            list_phim: [

            ]
        }
    },
    mounted() {
        this.getphim()
    },
    methods: {
        getphim() {
            axios
                .get('https://be24.deloydz.com/api/admin/phim/get-data')
                .then((res) => {
                    this.list_phim = res.data.data
                })
        }
    },
}
</script>
<style></style>