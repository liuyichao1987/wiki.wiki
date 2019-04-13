1.Swing使用了变体的MVC体系
  
component                           > Renderer/Editor  
                                             ^
     V                                      V  
model(负责数据) <                   >UIDelegate(渲染屏幕)

component担任了controller角色，对外提供api接口，对内负责协调，代表SwingAPI中具体组件的对象。

2.JComponent 是swing组件的基类，有键盘监听，包含add方法实现各种组件嵌套。

3.Swing基本组件
1）JLabel（显示域）、JButton（按钮）、JTextField（输入域）
2）JFrame(框架窗口容器)、JDialog（对话框）
3）JCombobox 、JPasswordField、JCheckBox、JRadioButton
4）JMenuBar、JMenu、JMenuItem
5）JSlider JSpinner 数字、日期选择
6）JToolbar(工具栏)、JToolTip（悬停提示）
7）JTextArea文本域
8）JOptionPane（提示对话框）、JScrollPane（滚动面板）
9）JList、JTable、JTree复杂数据组件

4.布局
对容器类组件使用setLayout（xxx）来指定布局
FlowLayout 流布局，从左至右，超出回行，JPanel的默认布局
GridLayout 网格布局，难以使用，一般不用
BorderLayout 方向布局，东南西北中概念，JFrame默认布局，在同一方位add后，新的组件会替代旧组件
BoxLayout 盒子布局
GridBagLayout 改进的网格布局
GroupLayout是jdk1.6新加入的布局，netbeans拖拽就是采用的这种布局，通过横向定位和纵向定位来确定控件位置，比较复杂难用。
CardLayout 卡片布局
SpringLayout Spring布局
FormLayout JGoodies提供的新的网格布局，项目大多采用此布局
为了实现一些常见的应用场景，我们经常将各种布局嵌套使用，尤其是Box、Border、Flow这三种基本的简单布局。

5.模型
将组件用到的数据封装成类，便于集中处理，实现MVC

6.事件驱动
实现动作，一般由实现ActionListener接口的类完成

7.容器
顶级容器不允许直接添加控件，需要调用内容窗格来添加组件。内容窗格也是容器类，可以设置布局。

8.重量组件与轻量组件
重量组件是在实现时直接与本地关联的主键，在本地不透明窗口中绘制。
轻量组件则不需要在透明窗口中绘制，可以有透明背景，一般被包含在重量组件中。
Swing中重量组件就指顶级容器，轻量组件指其他容器或组件。
与AWT相比，Swing是轻量的。

9.以下组件支持html
JButton,JLabel,JMenuItem,JMenu,JRadioButtonMenuItem,JCheckBoxMenuItem,JTabbedPane,JToolTip,JToggleButton,JCheckBox,JRadioButton
其中以在JLabel中使用最常见，以<html>标识字符串后可以实现自动换行。

10.JOptionPane
     show Message/Confirm/Input/Option Dialog
     其中，Message只有一个确认按钮，Confirm有确认和取消，Input增加了一个可返回的input域或单选域，option可定义多个按钮，并返回按钮序号。
相关参数定义有：
1）parentComponent父组件，一般为当前窗口。
2）message 指示文字，可为数组，可放入label、button、input等组件句柄
3）title标题文字
4）icon 显示用图标
5）messageType可选默认图标
6）xxxValues 自带值（可选值及默认值）

     InputDialog与OptionDialog是两个扩展类，定义了一些常见的应用场景。

11.JTextField限定长度及一些校验方法，需要使用setDocument方法并实现相关类

12.Swing组件继承结构


13.JTree用法
在未扩展的情况下，JTree对应一个TreeModel，TreeModel可由一个TreeNode来创建并初始化，一般为了定制功能，会将Node、Model、Render、Editor都进行继承扩展
1）JTree构造/初始化，用数据Model/Node等参数
2）节点外观，通过为Tree指定Renderer并设置Renderer状态实现自定义，也可以通过创建DefaultTreeCellRenderer子类来实现彻底的自定义
3）动态改变树的内容，应该用model的相应方法，用node的方法，内容变化但并未触发事件
4）增加监听
可为JTree增加mouselistener监视TreeSelecttionListener TreeExpansionListener TreeWillExpandListener
可为TreeModel增加TreeModelListener
5）JTree执行updateUI方法来刷新树

14.Swing之Renderer&Editor
1)Renderer与Editor各司其职，前者为显示状态，其组件无法监听事件，后者为编辑状态，可交互
 Cell是否可编辑由isCellEditorable决定
2)若Render与Editor显示内容相同，可在初始化时以策略模式相互复用
3）渲染器的setValue会覆盖model本身的setValueAt再显示

15.AWT事件派发线程（EDT）
该线程由虚拟机维护，一个Java进程仅一个派发线程，所有的GUI操作应都由派发线程调用，否则可能会有异常（界面线程与派发线程可能会相互调用）。
SwingUtilities.invokerLater将代码推入派发线程待调用（异步）。
SwingUtiliteis.invokerAndWait推入线程待用（同步）。
长时间运行的代码，一般会使用SwingWoker类另起线程，而不由派发线程直接调，并且该线程会由invokeLater推入EDT
这样既保证反应迅速，又保证GUI更新由派发线程完成，避免死锁。
最初的Swing框架（JFrame）最好也用invokeLater方法，以避免一些隐藏的问题；长时间任务应该调用SwingWorker来运行。

16.Swing的双缓存机制
1）AWT中某些控件在update时会进行清屏操作，因此会有闪烁现象，在覆写updata方法后能解决此问题。
2）Swing的大部分组件自身已支持双缓存，虽然Swing组件都有清屏动作，但由于双缓支持，一般不会有闪烁现象。但在paintComponent方法中绘制大量图像元素时，会有卡顿现象，即使覆写update也无用，只能通过另外实现的双缓存机制来提高绘制速度，从而解决该问题。
3）Swing实现双缓一般会覆写paintComponent方法，实现时要注意清屏动作是默认一致存在的。
4）Swing的paint方法会依次调用paintComponent、paintBorder、paintChildren,其中paintComponent调用时会调用ui.update,ui.paint。若覆写paint方法会造成背景色变化、组件显示异常、两个组件相互干扰等问题。（相互干扰可能跟内置的双缓存机制有关）paintComponent中未调用super.paint也会有同样问题。因此一般会覆写paintComponent方法，并在方法中首先调用super.paint()

17.Java中的重量级与轻量级概念

首先轻量级与重量级是一个相对的概念，主要是对应用框架使用方便性和所提供服务特性等方面做比较的。

比方说EJB就是一个重量级的框架，因为它对所编写的代码有限制，同时它也提供分布式等复杂的功能。

相比之下，Spring就是轻量级框架，因为它需要的只是普通的Java对象，它所提供的也只是足够中小应用使用的功能。

但是，随着Spring的发展，它也所具有的功能也越来越强大，而EJB的使用也在变得简单，所以这随着技术的发展，这个概率也需要更新。毕竟它的出现是为了和使用复杂的框架做区别，那么当各家都在不断吸收对方长处的时候这个界线就没有那么明显了。


轻量级组件与重量级组件

轻量级组件是指具有平台移植性，容易定制的组件；反之则称为重量级。

轻量级组件是用JAVA代码画出来的,这样具有平台移植性；而重量级组件是调用操作系统的函数画出来的组件,比如主窗体。如果混合重量级组件和轻量级组件容易引起重叠上的冲突。


JDK 1.2 之后，Java 有了另一组 GUI 的 API，叫做 Swing。因为 Swing 是 lightweight 的 API，所以无所不能，不但有各式各样先进的组件，而且连组件风格都可抽换。Swing 出现之后，大家很快地就不太使用 AWT 了。

不要以为 Swing 是用来取代 AWT 的，其实 Swing 是架构在 AWT 之上做出来的（Swing 有四个 heavyweight 组件），没有 AWT，也就不会有 Swing。Swing 的出现只是减少程序员直接使用 AWT 的机会，而不会让 AWT 消失。

一般javax.swing包里的组件大部分是轻量级的；java.awt里面的是重量级的。

后文，采用Swing组件和AWT组件说法，避免误解。


Swing是由100%纯Java实现的，Swing组件是用Java实现的轻量级（ light-weight）组件，没有本地代码，不依赖操作系统的支持，这是它与AWT组件的最大区别。


18.AWT、Swing组件详解

使用 AWT 时，屏幕上所看得到的组件都是继承自 java.awt.Component 而来。窗口、对话盒、 按钮、条列盒、下拉式条列盒 … 等，无一不是 Component。Swing 中亦是如此，所有的 Swing 组件都继承自 javax.swing.JComponent，而 JComponent 又继承自 Component。一个组件是轻量级或重量级的关键 就在于，它和底层的操作系统之间有没有关系。 

       

请注 意：虽然 Java 虚拟机器给人的感觉好象是一个操作系统，但它不是。Java 平台是架构在真正的一套操作系统之上的，为了取得操作系统的资源（比方说：磁盘驱动器、网络卡、屏幕）， Java 必须使用到原生码。所以，Java 的使用者接口必须和操作系统沟通，才能在画面上显示出窗口和组件。


---粗糙、老旧的 AWT---

AWT 透过「同侪系统（ peer system ）」来和操作系统沟通。每个使用者接口的对象都有一个对应的「同侪对象（ peer object）」，用来管理操作系统所提供的真正 使用者接口对象。比方说：如果你建立一个按钮（Button）对象，就会有一个按钮同侪（ ButtonPeer ）对象一请被建立， 此按钮同侪对象会请底层的操作系统建立一个真正的按钮。如果此程序是在 Windows 98 上执行，所建立的按钮自然是 Windows 98 的按钮。

AWT 组件的外观就会受到底层操作系统的影响。如果此程序是在 Solaris上执行，AWT 组件 看起来就是 X Windows 风味；如果此程序是在 Windows 上执行， AWT 组件看起来就是 Windows 风味。 这样的差异不晓得该说是特色还是 bug，有些人认为跨平台的程序就该随着底层的操作系统变化， 有些人认为跨平台的程序不应该随着操作系统改变而有不同的外观。

先不管这些分歧的意见，AWT 所使用的方式的确是带来一些严重的缺点。第一，这使得移植 AWT 的部分到不同平台相当困难。虽然大多数的图形化操作系统都有类似的基本组件，但外观和行为互异。 要让 AWT 在各个不同的平台上都能透过不同的同侪组件来可靠地运作，这是个难题。

另外，性能也是一大问题。你可能认为使用操作系统的原生组件应该比较快才是，其实是有这样的 可能，但不保证。执行纯 Java 或纯原生码都相当快，但是如果 Java 和底层的操作系统之间沟通太频仍， 系统的性能会下降。一个包含许多组件的 AWT 窗口中，也隐含着许多同侪对象，每个同侪对象都扮演着 AWT 组件和操作系统之间的沟通桥梁。对于复杂的接口来说， AWT 就很蹩脚。犹有甚者，原生组件在内存 管理上可能未臻理想。

有同侪对象的组件就称为「重量级组件」，因为他们很可能将你的程序陷入泥淖之中。 AWT的组件都是重量级的。

---Swing 快又好用---

Swing 使用有别于 AWT 的技巧，每个 Swing 组件都要负责画出自己的外观、负责处理 鼠标和键盘的事件，不需要同侪对象的帮忙。当然，某些方面还是要底层的操作系统沟通，但这也仅只在 窗口对象才需如此，所以顶层窗口和容器仍须要同侪对象。如果你在窗口上头放一些 Swing 组件，那么这些 组件是不需要同侪对象的，他们只需要在容器组件（这里指的是窗口）中画出自己的外观，并负责接收 处理来自容器对象的事件。比起 AWT，Swing 的方式大大地减少 Java 程序和底层操作系统之间的沟通频率。 这也意味着：使用 Swing 的程序一般都更能跨平台。只需要实做顶层容器的同侪接口， Swing 就可以 跨平台。其实， Swing 完全都是用 Java 撰写的，顶层容器的同侪接口是借自于 AWT 。除了这部分得依靠 AWT 之外，Swing 完全不用 AWT 的同侪系统。又因为 Swing 完全是用 Java 撰写的，不需移植就可以跨平台。

Swing 组件必须自行绘出外观，所以即使在不同的平台下，也能拥有一致的外观。而且，想要改变外观 很容易，只要设定一下即可。 Swing 甚至将此概念一般化成为可拆卸式的 Look & Feel，程序的整体外观风格可以随时转变。

---就像水和油不相溶一样（重叠问题）---

有一个重要的问题：轻量级组件和重量级组件可否和平共存？答案是：不一定，要看情形。你不应该混用AWT和 Swing 组件，否则情况可能会不是你所预期的。

如果轻量级和重量级组件之间有重叠，不管何者在上面，重量级组件一定会「看起来」在轻量级组件 的上面。比方说：重量级的按钮一定会「出现在」任何轻量级组件的上面，包括轻量级的选单 （ menu ）。反正请你记住一点，要么就全都用轻量级组件，要么就全都用重量级组件，但两者不要混用。如果 你正在改写旧有的程序代码，你可能常遇到这样的问题，当然你也可以花些心力让两者可以和平共存，但你 会遭遇到不少麻烦，不值得这么做。

---小心地绘图---

Swing 轻量级组件的巧妙之处在于绘图你以前可能写过程序设计出继承自 AWT 组件 （比方说 Canvas ）的类别，你必须override 原有的 paint() 来提供自己的绘图方式。在 Swing 中，你 也可以这么做。但是，如果此组件是容器组件，且包含其它组件的话，你不能单单只是 override 此容器组件的 paint() 。请牢记： Swing 组件必须在父容器中绘出自己的外观，换句话说， Swing 容器必须负责绘出自身所包含的所有组件之外观。

overrided 的 paint() 应该要呼叫 super.paint() 来照料这些子组件。或者，你也可以不要 override paint() 而去 override paintComponent() 。 paint() 会呼叫到 paintComponent() 。 paintComponent() 的责任很单纯，就只是负责绘出组件。


19.repaint和updateUI

----repaint---
当需要刷新组件显示时，repaint()方法是第一选择。
public void repaint()重绘此组件。（Component）

如果此组件是轻量组件，则此方法会尽快调用此组件的 paint 方法。否则此方法会尽快调用此组件的 update 方法。

分三种情况讨论：
Swing组件（轻量级）：
RepaintManager.currentManager(this).addDirtyRegion(this, x, y, width, height);
托管给RepaintManager,RepaintManager会尽快调用paint方法。paint方法进而调paintComponent、paintBorder、paintChildren。一般情况下重写paintComponent可修改组件外观，不会直接重写paint方法。

AWT组件（重量级）：
PaintEvent e = new PaintEvent(this, PaintEvent.UPDATE,new Rectangle(x, y, width, height));
Toolkit.getEventQueue().postEvent(e); 
托管给事件派发线程，线程会通过原生代码尽快调用update方法，从而调用paint方法。paint会直接调用原生代码。

JDialog、JFrame（顶层组件）：
根据RepaintManager.HANDLE_TOP_LEVEL_PAINT
//Whether or not the RepaintManager should handle paint requests for top levels.
若为true托管给RepaintManager，false则托管给事件派发线程。

通常情况下repaint()它是不会立即执行的，调用它后会有一个等待处理的过程。但repaint比较高效，会推迟实际的绘制并将多余的请求压缩到单个 paint 调用中。 

所以如何解决它的repaint()延时问题呢？ 
1.让它立即执行：使用paintImmediately()。 

2.使用SwingUtilities工具类中的invokeLater(Runnable doRun)方法；把你要在repaint()后执行的操作写在要执行的线程中；（它会把这个方法也加入到java内部事件队列中，它排在repaint()之后，所以一般情况下，它是等repaint()执行完之后才会执行，虽然这样达到效果，但并不理想）；

---updateUI---
updateUI方法是Swing组件的用法。从效果上看，updateUI的更新更及时。
对于JPanel等组件，当布局或子对象变化时，推荐使用updateUI

public void updateUI()UIManager 发出的关于 L&F 已经更改的通知。用 UIManager 的最新版本替换当前的 UI 对象

updateUI会调用setUI，并依次调用
firePropertyChange("UI", oldUI, newUI);
revalidate();  	//刷新布局
repaint();	//刷新组件，前面已经叙述

revalidate在派发线程中调用下面代码

if (SwingUtilities.isEventDispatchThread()) {
	invalidate();	//设置标示位
	RepaintManager.currentManager(this).addInvalidComponent(this);//调用validate()重新生成布局和位置
}
