// ===============================
// FULL PROJECT: QLSinhVien WinForms
// ===============================

// 1. DBConnection.cs
using System.Data.SqlClient;

public class DBConnection
{
    private string connStr = @"Data Source=.;Initial Catalog=QLSinhVien;Integrated Security=True";

    public SqlConnection GetConnection()
    {
        return new SqlConnection(connStr);
    }
}

// ===============================
// 2. UserBUS.cs
using System.Data.SqlClient;

public class UserBUS
{
    DBConnection db = new DBConnection();

    public string Login(string username, string password)
    {
        using (SqlConnection conn = db.GetConnection())
        {
            conn.Open();
            string query = "SELECT Role FROM TaiKhoan WHERE Username=@u AND Password=@p";

            SqlCommand cmd = new SqlCommand(query, conn);
            cmd.Parameters.AddWithValue("@u", username);
            cmd.Parameters.AddWithValue("@p", password);

            var result = cmd.ExecuteScalar();
            return result?.ToString();
        }
    }
}

// ===============================
// 3. DangKyBUS.cs
using System.Data.SqlClient;

public class DangKyBUS
{
    DBConnection db = new DBConnection();

    public bool DangKy(int maSV, int maHP)
    {
        using (SqlConnection conn = db.GetConnection())
        {
            conn.Open();

            string check = "SELECT COUNT(*) FROM DangKy WHERE MaSV=@sv AND MaHP=@hp";
            SqlCommand cmdCheck = new SqlCommand(check, conn);
            cmdCheck.Parameters.AddWithValue("@sv", maSV);
            cmdCheck.Parameters.AddWithValue("@hp", maHP);

            int count = (int)cmdCheck.ExecuteScalar();
            if (count > 0) return false;

            string insert = "INSERT INTO DangKy(MaSV,MaHP,NgayDangKy) VALUES(@sv,@hp,GETDATE())";
            SqlCommand cmd = new SqlCommand(insert, conn);
            cmd.Parameters.AddWithValue("@sv", maSV);
            cmd.Parameters.AddWithValue("@hp", maHP);

            cmd.ExecuteNonQuery();
            return true;
        }
    }
}

// ===============================
// 4. frmLogin.cs
using System;
using System.Windows.Forms;

public partial class frmLogin : Form
{
    public frmLogin()
    {
        InitializeComponent();
    }

    private void btnLogin_Click(object sender, EventArgs e)
    {
        UserBUS bus = new UserBUS();
        string role = bus.Login(txtUser.Text, txtPass.Text);

        if (role == "Student") new frmStudent().Show();
        else if (role == "Admin") new frmAdmin().Show();
        else if (role == "Staff") new frmStaff().Show();
        else MessageBox.Show("Sai tài khoản!");
    }
}

// ===============================
// 5. frmStudent.cs
using System;
using System.Windows.Forms;

public partial class frmStudent : Form
{
    public frmStudent()
    {
        InitializeComponent();
    }

    private void btnDangKy_Click(object sender, EventArgs e)
    {
        DangKyBUS bus = new DangKyBUS();

        int maSV = int.Parse(txtMaSV.Text);
        int maHP = int.Parse(txtMaHP.Text);

        if (bus.DangKy(maSV, maHP))
            MessageBox.Show("Đăng ký thành công");
        else
            MessageBox.Show("Đã đăng ký!");
    }
}

// ===============================
// 6. frmAdmin.cs
using System;
using System.Data.SqlClient;
using System.Windows.Forms;

public partial class frmAdmin : Form
{
    DBConnection db = new DBConnection();

    public frmAdmin()
    {
        InitializeComponent();
    }

    private void btnThem_Click(object sender, EventArgs e)
    {
        using (SqlConnection conn = db.GetConnection())
        {
            conn.Open();

            string query = "INSERT INTO TaiKhoan VALUES(@u,@p,@r)";
            SqlCommand cmd = new SqlCommand(query, conn);

            cmd.Parameters.AddWithValue("@u", txtUser.Text);
            cmd.Parameters.AddWithValue("@p", txtPass.Text);
            cmd.Parameters.AddWithValue("@r", cboRole.Text);

            cmd.ExecuteNonQuery();
            MessageBox.Show("Thêm thành công");
        }
    }
}

// ===============================
// 7. frmStaff.cs
using System.Windows.Forms;

public partial class frmStaff : Form
{
    public frmStaff()
    {
        InitializeComponent();
    }
}

// ===============================
// 8. Program.cs
using System;
using System.Windows.Forms;

static class Program
{
    [STAThread]
    static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new frmLogin());
    }
}

// ===============================
// 9. SQL DATABASE
/*
CREATE DATABASE QLSinhVien
GO
USE QLSinhVien

CREATE TABLE TaiKhoan(
 Username NVARCHAR(50) PRIMARY KEY,
 Password NVARCHAR(50),
 Role NVARCHAR(20)
)

CREATE TABLE DangKy(
 MaDK INT IDENTITY PRIMARY KEY,
 MaSV INT,
 MaHP INT,
 NgayDangKy DATE
)

INSERT INTO TaiKhoan VALUES('sv1','123','Student')
INSERT INTO TaiKhoan VALUES('admin','123','Admin')
INSERT INTO TaiKhoan VALUES('staff','123','Staff')
*/
