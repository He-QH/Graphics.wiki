启用默认双缓冲：this.SetStyle(ControlStyles.ResizeRedraw |
                   ControlStyles.OptimizedDoubleBuffer |
                   ControlStyles.AllPaintingInWmPaint, true);
     this.UpdateStyles();


1. BufferedGraphicsContext 类：负责单独分配和管理图形缓冲区。每个应用程序通常只有一个默认 BufferedGraphicsContext，

1. //返回一个 BufferedGraphicsContext 对象，表示当前的缓冲绘图环境。
BufferedGraphicsContext currentContext = BufferedGraphicsManager.Current


1. BufferedGraphics :具体的缓冲图形对象，用于在内存中进行绘图操作。
1. Allocate方法：参数e.Graphics，控件的Graphics对象，ClipRectangle；参数e.ClipRectangle，指定绘图的范围，避免在不需要的区域绘制内容。
1. BufferedGraphics myBuffer = currentContext.Allocate(e.Graphics, e.ClipRectangle);


1. BufferedGraphics 对象有一个 Graphics 属性，用于获取与缓冲图形对象关联的 Graphics 对象。这个 Graphics 对象的作用与普通的 Graphics 对象类似，但它是专门用于在缓冲区中进行绘图的。
  Graphics g = myBuffer.Graphics;



```
 private void panel1_Paint(object sender, PaintEventArgs e)
        {
            BufferedGraphicsContext currentContext = BufferedGraphicsManager.Current;

            BufferedGraphics myBuffer = currentContext.Allocate(e.Graphics, e.ClipRectangle);

            Graphics g = myBuffer.Graphics;

            g.Clear(this.BackColor);
            g.DrawRectangle(Pens.Black, 10, 10, 400, 400);
            g.DrawEllipse(Pens.Red, 10, 10, 100, 50);
            g.DrawLine(Pens.Green, 10, 100, 100, 200);

            myBuffer.Render(e.Graphics);  //呈现图像至关联的Graphics

            myBuffer.Dispose();
            g.Dispose();
        }
```