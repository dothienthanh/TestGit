<template>
    <div class="row">
        <div class="col-lg-12">
            <div class="card radius-10 border-top border-0 border-3 border-info">
                <div class="card-header d-flex justify-content-between">
                    <h4 class="mt-2"><b>DANH SÁCH NHAN VIEN</b></h4>
                    <button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#exampleModal">
                        Them nhan vien moi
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
                                <th class="text-center">Họ Và Tên</th>
                                <th class="text-center">Email</th>
                                <th class="text-center">dia chi</th>
                                <th class="text-center">Ngày Sinh</th>
                                <th class="text-center">chuc vu</th>
                                <th class="text-center">Tình Trạng</th>
                                <th class="text-center">Action</th>
                            </tr>
                        </thead>

                        <tbody>
                            <tr>
                                <td>1</td>
                                <td>Nguyen van A</td>
                                <td>nguyenvana@gmail.com</td>
                                <td>quang tri</td>
                                <td>12-3-1-2003</td>
                                <td>quan ly</td>
                                <td>
                                    <button class="btn btn-primary" style="width: 100%;">hoat dong</button>
                                </td>
                                <td class="" style="width: 180px;">
                                    <button class="btn btn-info me-3" data-bs-toggle="modal"
                                        data-bs-target="#updateModal">cap nhat</button>
                                    <button class="btn btn-danger" data-bs-toggle="modal"
                                        data-bs-target="#deleteModal">xoa</button>
                                </td>
                            </tr>
                            <tr>
                                <td>2</td>
                                <td>Nguyen van B</td>
                                <td>nguyenvanb@gmail.com</td>
                                <td>quang tri</td>
                                <td>12-3-1-2003</td>
                                <td>ke toan</td>
                                <td>
                                    <button class="btn btn-primary w-100">tam tat</button>
                                </td>
                                <td>
                                    <button class="btn btn-info me-3">cap nhat</button>
                                    <button class="btn btn-danger">xoa</button>
                                </td>
                            </tr>
                            <tr>
                                <td>3</td>
                                <td>Nguyen van C</td>
                                <td>nguyenvanc@gmail.com</td>
                                <td>quang tri</td>
                                <td>12-3-1-2003</td>
                                <td>bao ve</td>
                                <td>
                                    <button class="btn btn-primary w-100">hoat dong</button>
                                </td>
                                <td>
                                    <button class="btn btn-info me-3">cap nhat</button>
                                    <button class="btn btn-danger">xoa</button>
                                </td>
                            </tr>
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
                    <h5 class="modal-title">Them nhan vien moi</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Họ Và Tên</label>
                            <input type="text" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Email</label>
                            <input type="email" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Mật Khẩu</label>
                            <input type="password" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Xác nhận mật khẩu</label>
                            <input type="password" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Số điện thoại</label>
                            <input type="phone" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">ngày sinh</label>
                            <input type="date" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Địa chỉ</label>
                            <input type="text" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">tình trạng</label>
                            <select class="form-control ">
                                <option>hoạt động</option>
                                <option>không hoạt động</option>
                            </select>
                        </div>
                        <div class="col-md-12 mb-3">
                            <label class="form-label">tình trạng</label>
                            <select class="form-control ">
                                <option>chọn chức vụ</option>
                                <option>nhân viên</option>
                            </select>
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
    <!-- Modal cập nhật -->
    <div class="modal fade" id="updateModal" tabindex="-1" aria-hidden="true">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Cập nhật thông tin nhân viên</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Họ Và Tên</label>
                            <input type="text" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Email</label>
                            <input type="email" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Mật Khẩu</label>
                            <input type="password" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Xác nhận mật khẩu</label>
                            <input type="password" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Số điện thoại</label>
                            <input type="phone" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">ngày sinh</label>
                            <input type="date" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">Địa chỉ</label>
                            <input type="text" class="form-control" />
                        </div>
                        <div class="col-md-6 mb-3">
                            <label class="form-label">tình trạng</label>
                            <select class="form-control ">
                                <option>hoạt động</option>
                                <option>không hoạt động</option>
                            </select>
                        </div>
                        <div class="col-md-12 mb-3">
                            <label class="form-label">tình trạng</label>
                            <select class="form-control ">
                                <option>chọn chức vụ</option>
                                <option>nhân viên</option>
                            </select>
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
    <!-- modal xóa-->
    <div class="modal fade" id="deleteModal" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h1 class="modal-title fs-5" id="exampleModalLabel">xoa</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-lg-12">
                            <div class="card">
                                <div class="card-header">
                                    <div class="alert alert-danger" role="alert">
                                    ban co chac chan muon xoa nhan vien Nguyen Van A?
                                    </div>
                                </div>
                            </div>
                            <div class="card-body">
                            </div>
                        </div>
                        <div class="modal-footer">
                            <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                                dong
                            </button>
                            <button type="button" class="btn btn-primary" data-bs-dismiss="modal">
                                Xac nhan
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
