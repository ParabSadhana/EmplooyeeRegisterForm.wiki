protected void Button1_Click(object sender, EventArgs e)  
{  
    string strcon = "Data Source=.;uid=sa;pwd=Password$2;database=roham";  
    SqlConnection con = new SqlConnection(strcon);  
    SqlCommand com = new SqlCommand("CUser", con);  
    com.CommandType = System.Data.CommandType.StoredProcedure;  
    SqlParameter p1 = new SqlParameter("username", TextBoxusername.Text);  
    SqlParameter p2 = new SqlParameter("password", TextBoxpassword.Text);  
    com.Parameters.Add(p1);  
    com.Parameters.Add(p2);  
    con.Open();  
    SqlDataReader rd = com.ExecuteReader();  
    if (rd.HasRows)  
    {  
        rd.Read();  
        Label3.Text = "Login successful.";  
        Label3.Visible = true;  
    }  
    else  
    {  
        Label3.Text = "Invalid username or password.";  
        Label3.Visible = true;  
    }  
}