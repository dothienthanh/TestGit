<template>
    <div class="row">
        <div class="col-lg-4 col-md-12">
            <div class="card border-primary border-top border-3 border-0">
                <div class="card-header">
                    <h5 class="mt-3">Nhân Viên</h5>
                </div>
                <div class="card-body">
                    <label class="mb-2"><b>Họ Và Tên</b></label>
                    <input type="text" class="form-control mb-2" placeholder="Nhập Họ Và Tên">
                    <label class="mb-2"><b>Email</b></label>
                    <input type="text" class="form-control mb-2" placeholder="Nhập Email">
                    <label class="mb-2"><b>Số Điện Thoại</b></label>
                    <input type="text" class="form-control mb-2" placeholder="Nhập Số Điện Thoại">
                    <label class="mb-2"><b>Địa Chỉ</b></label>
                    <input type="text" class="form-control mb-2" placeholder="Nhập Địa Chỉ">
                    <label class="mb-2"><b>Chức Vụ</b></label>
                    <select class="form-control mb-2">
                        <option value="1">Admin</option>
                        <option value="2">Nhân Viên</option>
                        <option value="3">Quản Lý</option>
                    </select>
                </div>
                <div class="card-footer text-end">
                    <button class="btn btn-primary">Thêm Mới</button>
                </div>
            </div>
        </div>
    </div>
</template>
<script>
export default {
    
}
</script>
<style>
    
</style>